# scanner

A Python/boto3 command-line tool that scans an AWS account for security misconfigurations and reports them with severity and how to fix them.

Coming in Weeks 12–14: checks for public S3 buckets, open security groups, root account risks, over-permissive IAM policies, users without MFA, unencrypted storage, and missing CloudTrail; JSON and Markdown reports; an allowlist where every accepted finding needs a reason; tests that run in CI; a lab experiment with deliberately planted flaws; and a weekly scheduled scan.
