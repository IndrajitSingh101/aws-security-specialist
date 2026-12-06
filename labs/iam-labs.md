# IAM labs

These labs make the evaluation rules in [domains/04-iam.md](../domains/04-iam.md) visible. Run them in a sandbox account with an admin principal you can still use if a policy is wrong. Do not attach these policies to the principal you are using to run the CLI.

Cost: Labs 1–4 and 6 are IAM and S3. An empty bucket is cents. Lab 5 creates a KMS key, which is about one US dollar per month until you schedule deletion. Clean up the same day.

Set a region and a prefix once:

```bash
export AWS_DEFAULT_REGION=us-east-1
export PREFIX=scs-lab
export ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
```

You need the AWS CLI and `jq`.

## Lab 1 — A bucket policy can allow a role that has no S3 identity policy

What you are proving: in the same account, a resource policy is a grant.

Create a role that trusts your account root, with no identity policy attached. Then allow only that role in a bucket policy.

```bash
aws iam create-role \
  --role-name ${PREFIX}-reader \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::'"${ACCOUNT}"':root"},
      "Action": "sts:AssumeRole"
    }]
  }'

aws s3api create-bucket --bucket ${PREFIX}-objects-${ACCOUNT}

# Put one object as yourself, before the bucket policy locks the bucket down.
echo hello > /tmp/hello.txt
aws s3api put-object --bucket ${PREFIX}-objects-${ACCOUNT} --key hello.txt --body /tmp/hello.txt

cat > /tmp/bucket-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AllowReaderRole",
    "Effect": "Allow",
    "Principal": {"AWS": "arn:aws:iam::${ACCOUNT}:role/${PREFIX}-reader"},
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::${PREFIX}-objects-${ACCOUNT}/hello.txt"
  }]
}
EOF
aws s3api put-bucket-policy --bucket ${PREFIX}-objects-${ACCOUNT} --policy file:///tmp/bucket-policy.json
```

Assume the role and read the object. The role has no identity-based S3 permission.

```bash
CREDS=$(aws sts assume-role \
  --role-arn arn:aws:iam::${ACCOUNT}:role/${PREFIX}-reader \
  --role-session-name lab1 \
  --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' \
  --output text)
export AWS_ACCESS_KEY_ID=$(echo "$CREDS" | awk '{print $1}')
export AWS_SECRET_ACCESS_KEY=$(echo "$CREDS" | awk '{print $2}')
export AWS_SESSION_TOKEN=$(echo "$CREDS" | awk '{print $3}')

aws s3api get-object --bucket ${PREFIX}-objects-${ACCOUNT} --key hello.txt /tmp/out.txt
cat /tmp/out.txt
```

Expected: the file contains `hello`. Clear the session credentials before the next lab (`unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN`).

On paper, write trace 1 from the IAM notes and confirm it matches what you just saw.

## Lab 2 — A permissions boundary beats AdministratorAccess

What you are proving: the boundary is a ceiling on identity-based policies, and an allow in the boundary is not itself the grant. The role gets `AdministratorAccess` and a boundary that only lists S3 read and STS.

```bash
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN

cat > /tmp/boundary.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:ListBucket", "s3:ListAllMyBuckets"],
    "Resource": "*"
  }]
}
EOF

aws iam create-policy \
  --policy-name ${PREFIX}-boundary \
  --policy-document file:///tmp/boundary.json

BOUNDARY_ARN=$(aws iam list-policies --scope Local \
  --query "Policies[?PolicyName=='${PREFIX}-boundary'].Arn" --output text)

aws iam create-role \
  --role-name ${PREFIX}-bounded-admin \
  --permissions-boundary "$BOUNDARY_ARN" \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::'"${ACCOUNT}"':root"},
      "Action": "sts:AssumeRole"
    }]
  }'

aws iam attach-role-policy \
  --role-name ${PREFIX}-bounded-admin \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
```

Assume it and try two calls.

```bash
CREDS=$(aws sts assume-role \
  --role-arn arn:aws:iam::${ACCOUNT}:role/${PREFIX}-bounded-admin \
  --role-session-name lab2 \
  --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' --output text)
export AWS_ACCESS_KEY_ID=$(echo "$CREDS" | awk '{print $1}')
export AWS_SECRET_ACCESS_KEY=$(echo "$CREDS" | awk '{print $2}')
export AWS_SESSION_TOKEN=$(echo "$CREDS" | awk '{print $3}')

aws s3api list-buckets
aws iam list-roles --max-items 1
```

Expected: `list-buckets` succeeds because both the admin policy and the boundary allow it. `iam:ListRoles` is in `AdministratorAccess` and is not in the boundary, so it is denied.

Unset the session credentials again.

Optional extra, if Lab 1's bucket still allows only the reader role: assume `scs-lab-bounded-admin` and try `GetObject` on `hello.txt`. The admin identity policy allows it, the boundary allows it, and the bucket policy does not mention this role. There is no identity-side deny. Predict the result before you run it, using same-account OR logic. Then compare. The bucket policy here does not contain a deny, and it is not the only possible grant: the identity path already allows `GetObject` on `*`. So this role can read the object even though the bucket policy's allow names a different role. An allow in a resource policy is not an exclusive allow-list unless a deny says so.

## Lab 3 — A session policy can only shrink the role

```bash
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN

aws iam create-role \
  --role-name ${PREFIX}-s3-lister \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::'"${ACCOUNT}"':root"},
      "Action": "sts:AssumeRole"
    }]
  }'

aws iam attach-role-policy \
  --role-name ${PREFIX}-s3-lister \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

CREDS=$(aws sts assume-role \
  --role-arn arn:aws:iam::${ACCOUNT}:role/${PREFIX}-s3-lister \
  --role-session-name lab3 \
  --policy '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"s3:ListAllMyBuckets","Resource":"*"}]}' \
  --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' --output text)

export AWS_ACCESS_KEY_ID=$(echo "$CREDS" | awk '{print $1}')
export AWS_SECRET_ACCESS_KEY=$(echo "$CREDS" | awk '{print $2}')
export AWS_SESSION_TOKEN=$(echo "$CREDS" | awk '{print $3}')

aws s3api list-buckets
aws s3api list-objects-v2 --bucket ${PREFIX}-objects-${ACCOUNT}
```

Expected: listing buckets succeeds. Listing objects fails. The role's identity policy allows both. The session policy allows only `ListAllMyBuckets`. The session is the intersection.

Also try, on paper: could this session policy have added `iam:CreateUser`? No. The role has no such allow, and a session policy cannot add one.

Unset the session credentials.

## Lab 4 — External ID on a trust

Paper plus a live deny. Create a role whose trust requires an external id, assume it once without the id, once with it.

```bash
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN

aws iam create-role \
  --role-name ${PREFIX}-vendor \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::'"${ACCOUNT}"':root"},
      "Action": "sts:AssumeRole",
      "Condition": {"StringEquals": {"sts:ExternalId": "customer-94821"}}
    }]
  }'

aws sts assume-role \
  --role-arn arn:aws:iam::${ACCOUNT}:role/${PREFIX}-vendor \
  --role-session-name noid

aws sts assume-role \
  --role-arn arn:aws:iam::${ACCOUNT}:role/${PREFIX}-vendor \
  --role-session-name withid \
  --external-id customer-94821
```

Expected: the first assumption is denied. The second returns credentials. In a real vendor design the principal would be the vendor account, not your own root. The condition is the part to remember.

## Lab 5 — A key policy that does not delegate to IAM

What you are proving: `kms:Decrypt` in an identity policy is useless until the key policy allows IAM in that account to matter.

This lab uses a second role, `scs-lab-key-user`, with an identity allow for the key, and a key policy that grants encrypt and decrypt only to your current IAM principal ARN. The role is not in the key policy, and account root is not in the key policy.

```bash
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN
CALLER_ARN=$(aws sts get-caller-identity --query Arn --output text)
# Key policies take an IAM user or role ARN. get-caller-identity returns a
# session ARN when you are on an assumed role, and KMS will not accept that.
case "$CALLER_ARN" in
  arn:aws:sts::*:assumed-role/*)
    ROLE_NAME=$(echo "$CALLER_ARN" | cut -d/ -f2)
    CALLER_ARN="arn:aws:iam::${ACCOUNT}:role/${ROLE_NAME}"
    echo "Using role ARN ${CALLER_ARN}"
    echo "If this role has a path (IAM Identity Center roles do), replace CALLER_ARN with the role ARN from the IAM console before continuing."
    ;;
esac

aws iam create-role \
  --role-name ${PREFIX}-key-user \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::'"${ACCOUNT}"':root"},
      "Action": "sts:AssumeRole"
    }]
  }'

# Create the key first with a policy that lets YOU administer it.
# Without this, you can lock yourself out of the key.
cat > /tmp/key-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "CallerOnly",
    "Effect": "Allow",
    "Principal": {"AWS": "${CALLER_ARN}"},
    "Action": "kms:*",
    "Resource": "*"
  }]
}
EOF

KEY_ID=$(aws kms create-key \
  --description "${PREFIX} evaluation lab" \
  --policy file:///tmp/key-policy.json \
  --query KeyMetadata.KeyId --output text)
KEY_ARN=$(aws kms describe-key --key-id "$KEY_ID" --query KeyMetadata.Arn --output text)
echo "Key ARN: $KEY_ARN"

cat > /tmp/key-user.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["kms:Encrypt", "kms:Decrypt", "kms:DescribeKey"],
    "Resource": "${KEY_ARN}"
  }]
}
EOF
aws iam put-role-policy \
  --role-name ${PREFIX}-key-user \
  --policy-name use-key \
  --policy-document file:///tmp/key-user.json

CREDS=$(aws sts assume-role \
  --role-arn arn:aws:iam::${ACCOUNT}:role/${PREFIX}-key-user \
  --role-session-name lab5 \
  --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' --output text)
export AWS_ACCESS_KEY_ID=$(echo "$CREDS" | awk '{print $1}')
export AWS_SECRET_ACCESS_KEY=$(echo "$CREDS" | awk '{print $2}')
export AWS_SESSION_TOKEN=$(echo "$CREDS" | awk '{print $3}')

aws kms encrypt --key-id "$KEY_ID" --plaintext "abc" --query CiphertextBlob --output text
```

Expected: access denied, even though the role identity policy allows `kms:Encrypt`. The key policy never allowed this role and never allowed account root.

Unset credentials. Then update the key policy to add the standard account-root delegation, and repeat the encrypt as the role. Keep your caller statement so you do not lock the key.

```bash
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN

cat > /tmp/key-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CallerAdmin",
      "Effect": "Allow",
      "Principal": {"AWS": "${CALLER_ARN}"},
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "EnableIAM",
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::${ACCOUNT}:root"},
      "Action": "kms:*",
      "Resource": "*"
    }
  ]
}
EOF
aws kms put-key-policy --key-id "$KEY_ID" --policy-name default --policy file:///tmp/key-policy.json
```

Assume `scs-lab-key-user` again and repeat `kms encrypt`. Expected: a ciphertext blob. The identity policy was unchanged. The key policy is what started honoring IAM.

Schedule deletion when you finish:

```bash
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN
aws kms schedule-key-deletion --key-id "$KEY_ID" --pending-window-in-days 7
```

## Lab 6 — Read a real deny

Use the denied `iam:ListRoles` call from Lab 2. Assume the bounded role, run the call so it fails, and if the error contains an encoded authorization message, decode it with your admin credentials.

```bash
# after the failed call, with the message copied:
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN
aws sts decode-authorization-message --encoded-message 'ENCODED_STRING_HERE'
```

Expected: the decoded JSON mentions the boundary. This is the first place to look in production after CloudTrail shows `AccessDenied`, when the service returned an encoded message. If there is no encoded message, the deny came from a layer that does not return one. Check the resource policy, the key policy, the SCP, and the RCP next.

## Lab 7 — Paper labs for the org features

Do these in writing. Run them only if you have a sandbox organization and you are sure the target is a single test account.

**SCP.** An OU policy allows `s3:*` and `ec2:*` only, and `FullAWSAccess` is detached from that OU. A role in a member account has `AdministratorAccess`. Predict `iam:ListRoles`, `s3:ListAllMyBuckets`, and a service-linked role calling its own service. Then check those predictions against section 4 of the IAM notes.

**RCP.** A bucket policy allows `s3:GetObject` to `*`. An RCP denies `s3:*` when `aws:PrincipalOrgID` differs from your organization and the caller is not an AWS service. Predict an anonymous GET, a role in your org, and CloudTrail writing logs. The third one is why the service exemption exists.

**Confused deputy, service form.** Write the trust policy for a role that CloudTrail assumes, with `aws:SourceArn` equal to the trail ARN and `aws:SourceAccount` equal to the account. Compare it with the external-id trust from Lab 4. Different partners, same threat.

**ABAC.** Write one identity policy that allows `s3:GetObject` only when `aws:PrincipalTag/team` equals `${aws:ResourceTag/team}`, and a second statement that denies `s3:PutObjectTagging` unless `aws:PrincipalArn` is the tag-admin role. Explain how a principal would otherwise relabel another team's object.

## Cleanup

```bash
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN

aws s3api delete-object --bucket ${PREFIX}-objects-${ACCOUNT} --key hello.txt
aws s3api delete-bucket-policy --bucket ${PREFIX}-objects-${ACCOUNT}
aws s3api delete-bucket --bucket ${PREFIX}-objects-${ACCOUNT}

for role in ${PREFIX}-reader ${PREFIX}-bounded-admin ${PREFIX}-s3-lister ${PREFIX}-vendor ${PREFIX}-key-user; do
  aws iam list-attached-role-policies --role-name "$role" \
    --query 'AttachedPolicies[].PolicyArn' --output text 2>/dev/null | \
    xargs -n1 -I{} aws iam detach-role-policy --role-name "$role" --policy-arn {}
  aws iam list-role-policies --role-name "$role" \
    --query 'PolicyNames[]' --output text 2>/dev/null | \
    xargs -n1 -I{} aws iam delete-role-policy --role-name "$role" --policy-name {}
  aws iam delete-role --role-name "$role"
done

BOUNDARY_ARN=$(aws iam list-policies --scope Local \
  --query "Policies[?PolicyName=='${PREFIX}-boundary'].Arn" --output text)
aws iam delete-policy --policy-arn "$BOUNDARY_ARN"
```

Confirm the KMS key from Lab 5 is pending deletion (`aws kms describe-key`). A pending deletion still bills until the window ends. Seven days is the shortest window.
