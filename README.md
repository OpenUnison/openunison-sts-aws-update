# Refresh Issuer to AWS CloudFront

This chart automates pushing new OIDC issuer discovery files to an S3 bucket and invalidates the CloudFormation cache so any tools reliant on the issuer will be able to load the new public key data.  It is built on top of the `openunison-sts` charts.  This chart will integrate with the OpenUnison Operator to automatically trigger the push when a `Secret` storing the keypair is updated.

***diagram of process***

## AWS IAM Permissions

Prior to enabling the automation of pushing the updated issuer documents to S3, you need your IAM role to support both pushing the issuer docs to s3 and invalidating the CloudFormation cache.  The below policy needs to be updated with your account's information:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowListBucket",
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket",
                "s3:GetBucketLocation"
            ],
            "Resource": "arn:aws:s3:::openunison-sts-1"
        },
        {
            "Sid": "AllowSyncObjects",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject",
                "s3:GetObjectTagging",
                "s3:PutObjectTagging"
            ],
            "Resource": "arn:aws:s3:::openunison-sts-1/*"
        },
        {
            "Sid": "AllowCloudFrontInvalidation",
            "Effect": "Allow",
            "Action": [
                "cloudfront:CreateInvalidation",
                "cloudfront:GetInvalidation",
                "cloudfront:ListInvalidations"
            ],
            "Resource": "arn:aws:cloudfront::XXXXXXXX:distribution/E3CB0ZA0UPIY2W"
        }
    ]
}
```

***NOTE:*** If you have multiple S3 Bucket/CloudFront pairs, this policy will need to be updated to include them as well.  Make sure to attach this policy to the role associated with the identity provider you configured in IAM for the update process.

## Deployment Instructions

The first step is to deploy the [Kubernetes Security Token Service](kube-sts/#amazon-web-services) with your AWS account.  ***NOTE:*** use a secondary identity provider and trust relationship with a different key.  The process can't update its own key, so will need to still be updated manually.

Under the `sts` configuration, include information the name of the STS that defines the trust with AWS and the role to assume when pushing the updated information to S3 and invalidating the CloudFront cache.

```yaml
sts:
  controlplane:
    name: aws-role-cp # name of the STS defined under endpoints
    role: arn:aws:iam::XXXXX:role/openunison-sts-aws-cp # The IAM role to assume when pushing to S3 and invalidating the CloudFront cache
```

Next, for each STS add the S3 bucket name and the CloudFront distribution id:

```yaml
sts:
  endpoints:
  - name: aws
    audience: sts.aws.com
    path: /aws
    azRules:
    - scope: filter
      constraint: "(&(namespace=cert-manager)(saname=cert-manager)(pod-name=*))"
    issuer:
      host: "d1gmws0nm24jnx.cloudfront.net"
      keypair: "sts-aws"
    injector:
      label: aws-role
      token_environment_variable_name: "AWS_WEB_IDENTITY_TOKEN_FILE"
      label_value_environment_variable_name: "AWS_ROLE_ARN"
      
    
    # sts update information
    s3_bucket: openunison-sts-1aws
    cf_distroid: EXXXXXXXXX
```

Finally, deploy the chart with your values.yaml:

```bash
$ helm install openunison-sts-update /path/to/chart -n openunison -f /path/to/values.yaml
```

## Automating Updates

Once the chart is deployed, the last step is to configure the backing `Secret` with the `tremolo.io/update-webhook` annotation set to the URL for your STS with the path `/sts-update/STS_NAME`.  If your sts name's `aws` then the path would be `/sts-update/aws`.  This URL requires the operator's `ServiceAccount` token to be authenticated.

```yaml
kind: Secret
apiVersion: v1
metadata:
  name: aws-sts-certificate
  namespace: openunison
  annotations:
    # URL for the update is always /sts-update/STS_NAME
    tremolo.io/update-webhook: https://sts.kcdtoronto.tremolo.dev/sts-update/aws
data:
  ca.crt: ...
  tls.crt: ...
  tls.key: ...
type: kubernetes.io/tls
```

If using cert-manager to generate this key, a `Certificate` object would look like:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: sts-aws-certificate
  namespace: openunison
spec:
  commonName: aws-sts
  dnsNames:
  - aws-sts
  duration: 8760h
  issuerRef:
    group: cert-manager.io
    kind: ClusterIssuer
    name: root-ca-clusterissuer
  privateKey:
    algorithm: RSA
    encoding: PKCS1
    rotationPolicy: Always
    size: 2048
  renewBefore: 720h
  secretName: aws-sts-certificate
  secretTemplate:
    annotations:
      tremolo.io/update-webhook: https://sts.kcdtoronto.tremolo.dev/sts-update/aws
```

This the `Secret` associated with this `Certificate` is updated or re-created it triggers a call wo the update-webhook URL which kicks off a `Job` with the appropriate labels and annotations to push the new issuer documents to S3 and invalidate the CloudFront cache.