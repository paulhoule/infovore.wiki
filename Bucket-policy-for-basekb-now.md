```
{
	"Id": "Policy1396900434353",
	"Statement": [
		{
			"Sid": "Stmt1396900417704",
			"Action": [
				"s3:GetBucketAcl",
				"s3:GetBucketLocation",
				"s3:ListBucket"
			],
			"Effect": "Allow",
			"Resource": "arn:aws:s3:::basekb-now",
			"Principal": {
				"AWS": [
					"*"
				]
			}
		},
		{
			"Sid": "Stmt1396900417704prime",
			"Action": [
				"s3:GetObject",
				"s3:GetObjectAcl"
			],
			"Effect": "Allow",
			"Resource": "arn:aws:s3:::basekb-now/*",
			"Principal": {
				"AWS": [
					"*"
				]
			}
		}
	]
}
```