# 概要
Terraformを使用してGPGを使用したパスワード設定を行なったIAMユーザーの作成  
別にTerraformを使用しなくても作成できるが一応

# 目次
1. IAMユーザー作成の準備
1. GPGを使用して公開鍵を作成して設定
1. Administrator権限のユーザーでterrafoorm apply

## 1 IAMユーザー作成の準備
まずはIAMユーザーを作成するtfファイルの作成
```
.
├── README.md
├── iam.tf
├── outputs.tf
├── terraform.tf
├── terraform.tfvars
├── terraform.tfvars.sample
└── variable.tf
```
実際にIAMユーザーを作成する`iam.tf`
```hcl
# 必要なリソースだけ許可を与える
data "aws_iam_policy_document" "assume_role" {
  statement {
    effect = "Allow"
    actions = [
      "sts:AssumeRole"
    ]
  }
}

resource "aws_iam_policy" "admin" {
  name   = "${var.name_prefix}_admin"
  policy = data.aws_iam_policy_document.assume_role
}

resource "aws_iam_user" "admin" {
  name = "${var.name_prefix}_admin"
}

resource "aws_iam_user_policy_attachment" "admin" {
  user       = aws_iam_user.admin.name
  policy_arn = aws_iam_policy.admin.arn
}

# ここからが本題
resource "aws_iam_user_login_profile" "admin" {
  user                    = aws_iam_user.admin.name
  pgp_key                 = var.pgp_key
  password_reset_required = false
  depends_on              = [aws_iam_user.admin]
}

resource "aws_iam_access_key" "admin" {
  user    = aws_iam_user.admin.name
  pgp_key = var.pgp_key
}
```
`terraform.tf`は関係ないので割愛  
`variable.tf`は必要な所だけ抜粋
```hcl
variable "pgp_key" {
  description = "IAMユーザーのパスワード生成で利用するpgpの公開鍵（base64形式）"
  type        = string
}
```
値を出力する`outputs.tf`
```hcl
output "first_password" {
  value       = aws_iam_user_login_profile.admin.encrypted_password
  description = "IAMユーザーの暗号化されたパスワード"
}

output "secret_access" {
  value       = aws_iam_access_key.admin.encrypted_secret
  description = "IAMユーザーの暗号化されたシークレットキー"
}
```