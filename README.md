# CloudFormation Nested Stack Template : Glue Crawler

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-crawler?label=Release)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-crawler/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-crawler/actions/workflows/ci.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-crawler/actions/workflows/ci.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-crawler)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-crawler/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-crawler)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-crawler/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-YAML-blue)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-crawler)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-crawler)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-crawler/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-crawler)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-crawler)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-crawler)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-crawler)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-crawler)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-crawler/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/84de4a945a9899c87024fe2c3d55a5b9/raw/cfn-nested-aws-glue-crawler.json)](https://gist.github.com/subhamay-bhattacharyya/84de4a945a9899c87024fe2c3d55a5b9)

---

This repository contains a nested CloudFormation template that deploys an AWS Glue crawler, which crawls an existing S3 location and registers the discovered schema as tables in the Glue Data Catalog.

## Overview

This is a **nested stack template** designed to be invoked from a parent/root CloudFormation stack. The template is stored in this repository and should be uploaded to an S3 bucket for reference by parent stacks.

## Template File

- **`templates/template.yaml`** — Creates the Glue crawler, and in CI builds also its Data Catalog database and IAM role

## Template Features

- ✅ Glue crawler that crawls an S3 bucket, or a key prefix within it
- ✅ Optional cron schedule; without one, the crawler runs on demand only
- ✅ Optional table prefix for crawled tables
- ✅ Smart crawler naming (project prefix, account ID, environment, region)
- ✅ CI-only database and IAM role creation, controlled by `CiSuffix`
- ✅ Least-privilege IAM role: read-only S3 access scoped to the target bucket and prefix, in the same account
- ✅ Schema updates written to the Data Catalog; deleted objects are logged, not removed from the catalog

## Parameters

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `ProjectName` | String | `cfn-nested` | Project name, used as a crawler name prefix. Lowercase letters, numbers and hyphens, max 20 characters |
| `CrawlerBaseName` | String | `cfn-glue-crawler` | Base name for the crawler |
| `Environment` | String | `devl` | Deployment environment: `devl`, `test` or `prod` |
| `CiSuffix` | String | `""` | Optional CI suffix. When set, the crawler name includes it and the database and IAM role are created |
| `DatabaseName` | String | `cfn_glue_crawler_db` | Glue Data Catalog database name. Lowercase letters, numbers and underscores only. Must already exist when `CiSuffix` is empty |
| `TablePrefix` | String | `""` | Optional prefix for every table the crawler creates |
| `S3TargetBucketName` | String | — | **Required.** Existing S3 bucket the crawler crawls |
| `S3TargetPrefix` | String | `""` | Optional key prefix within the bucket. Empty crawls the whole bucket |
| `CrawlerSchedule` | String | `""` | Optional cron expression, e.g. `cron(0 12 * * ? *)`. Empty means on-demand runs only |
| `ExistingCrawlerRoleArn` | String | `""` | ARN of an existing IAM role for the crawler. **Required when `CiSuffix` is empty**, because the role is only created in CI builds |

## Conditional Resources

| Resource | Created When | Notes |
| ----------- | ------------- | ------- |
| `GlueCrawler` | Always | Uses the CI-created role when `CiSuffix` is set, otherwise `ExistingCrawlerRoleArn` |
| `GlueDatabase` | `CiSuffix` is set | Otherwise the crawler writes to the database named by `DatabaseName`, which must already exist |
| `GlueCrawlerRole` | `CiSuffix` is set | IAM role with `AWSGlueServiceRole` and read-only access to the target bucket and prefix |

**Validation rule:** if `CiSuffix` is empty, `ExistingCrawlerRoleArn` must be provided. The stack fails to deploy otherwise.

**IAM role requirements:** an existing role passed in via `ExistingCrawlerRoleArn` should have the same permissions the template grants: `AWSGlueServiceRole` and `s3:GetObject`/`s3:ListBucket` on the target location. The template does not verify this.

## Outputs

- `CrawlerName` — Name of the Glue crawler
- `CrawlerRoleArn` — ARN of the role used by the crawler (created or existing)
- `DatabaseName` — Name of the Glue Data Catalog database

Each output is exported as `${AWS::StackName}-<OutputName>` for cross-stack references.

## Usage

### 1. Upload the Template to S3

```bash
aws s3 cp templates/template.yaml s3://your-cfn-bucket/templates/glue-crawler.yaml
```

### 2. Reference from Parent Stack

```yaml
GlueCrawlerNestedStack:
  Type: AWS::CloudFormation::Stack
  Properties:
    TemplateURL: https://s3.amazonaws.com/your-cfn-bucket/templates/glue-crawler.yaml
    Parameters:
      ProjectName: !Ref ProjectName
      CrawlerBaseName: cfn-glue-crawler
      Environment: !Ref Environment
      CiSuffix: !Ref CiSuffix
      DatabaseName: my_project_db
      S3TargetBucketName: !Ref DataBucketName
      S3TargetPrefix: raw/
      CrawlerSchedule: cron(0 12 * * ? *)
      ExistingCrawlerRoleArn: !Ref ExistingRoleArn
    Tags:
      - Key: Environment
        Value: !Ref Environment

Outputs:
  CrawlerName:
    Value: !GetAtt GlueCrawlerNestedStack.Outputs.CrawlerName
  CrawlerRoleArn:
    Value: !GetAtt GlueCrawlerNestedStack.Outputs.CrawlerRoleArn
```

`ExistingRoleArn` is a parent-stack parameter you define. Set it when `CiSuffix` is empty; when `CiSuffix` is set, the template creates its own role and ignores the value.

### 3. Deploy Using AWS CLI

The template creates IAM resources with generated names, so deploy with `CAPABILITY_IAM`.

#### Option A: Outside CI (no CI suffix)

The crawler uses an existing role and an existing database:

```bash
aws cloudformation deploy \
  --template-file templates/template.yaml \
  --stack-name cfn-glue-crawler-devl \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides \
    ProjectName=myproject \
    Environment=devl \
    DatabaseName=my_project_db \
    S3TargetBucketName=my-data-bucket \
    S3TargetPrefix=raw/ \
    ExistingCrawlerRoleArn=arn:aws:iam::123456789012:role/my-glue-crawler-role
```

#### Option B: CI Build (with CI suffix)

The template creates the database and role, so no existing role ARN is needed:

```bash
aws cloudformation deploy \
  --template-file templates/template.yaml \
  --stack-name cfn-glue-crawler-devl-ci \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides \
    ProjectName=myproject \
    Environment=devl \
    CiSuffix=$CI_PIPELINE_ID \
    DatabaseName=my_project_ci_db \
    S3TargetBucketName=my-data-bucket
```

The parameter file `templates/parameters.json` holds the defaults for `ProjectName`, `Environment` and `CiSuffix`. It does not yet include `S3TargetBucketName`, so add that value before using it.

## Crawler Naming Convention

The crawler name follows this pattern:

**Without CI Suffix:**

```bash
{ProjectName}-{CrawlerBaseName}-{AccountId}-{Environment}-{Region}
```

Example: `myproject-cfn-glue-crawler-123456789012-devl-us-east-1`

**With CI Suffix:**

```bash
{ProjectName}-{CrawlerBaseName}-{AccountId}-{Environment}-{Region}-{CiSuffix}
```

Example: `myproject-cfn-glue-crawler-123456789012-devl-us-east-1-pipeline-12345`

## Best Practices Implemented

- ✅ Least-privilege IAM role scoped to the target bucket and prefix in the same account
- ✅ Optional CI suffix for unique, disposable deployments
- ✅ Validation rule that prevents deploying without a crawler role outside CI
- ✅ Schema changes recorded in the Data Catalog, with deletions logged instead of applied
- ✅ Export values for cross-stack references

## License

MIT
