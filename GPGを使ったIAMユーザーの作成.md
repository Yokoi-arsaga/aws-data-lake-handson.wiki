# 概要
Terraformを使用してGPGを使用したパスワード設定を行なったIAMユーザーの作成  
別にTerraformを使用しなくても作成できるが一応

# 目次
1. IAMユーザー作成の準備
1. GPGを使用して公開鍵を作成
1. 作成した鍵をexportして設定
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
`terraform.tfvars`には現時点では空欄
```hcl
pgp_key=""
```
## 2 GPGを使用して公開鍵を作成して設定
ユーザーの作成にあたってパスワードを暗号化するために公開鍵を作成する必要があります。  
詳しくは[日本語公式サイト](http://gnupg.hclippr.com/documents/howto/)参照
  
まずはGPGをインストールします
```zsh
brew install gpg
gpg --version
```
インストールが無事に完了したらキーを作成します
```zsh
gpg --full-generate-key
```
鍵の種類を聞かれるので2で答えます
```
ご希望の鍵の種類を選択してください:
   (1) RSA と RSA
   (2) DSA と Elgamal
   (3) DSA (署名のみ)
   (4) RSA (署名のみ)
   (9) ECC (署名と暗号化) *デフォルト
  (10) ECC (署名のみ)
  (14) カードに存在する鍵
あなたの選択は? 2
```
ビット長は1024くらいで
```
DSA 鍵は 1024 から 3072 ビットの長さで可能です。
鍵長は? (2048) 1024
要求された鍵長は1024ビット
```
あんまり良くないとは思いますが、一旦有効期限無期限で
```
鍵の有効期限を指定してください。
         0 = 鍵は無期限
      <n>  = 鍵は n 日間で期限切れ
      <n>w = 鍵は n 週間で期限切れ
      <n>m = 鍵は n か月間で期限切れ
      <n>y = 鍵は n 年間で期限切れ
鍵の有効期間は? (0)0
```
次に本名を聞かれますが、これがユーザーIDになります。
本名以外は適当でいいです。
```
本名: data-lake-admin
電子メール・アドレス: yokoiakinori4522@gmail.com
コメント: aws data lake handson
次のユーザIDを選択しました:
    "data-lake-admin (aws data lake handson) <yokoiakinori4522@gmail.com>"
```
Oを押すと鍵の生成が開始されます。  
この際にパスフレーズの入力を求められますが、これは作成する鍵の設定変更に対するパスワードになるのでなるべく設定しましょう。  
エントロピーがどうのと出ますが私の環境では関係なくすぐに終了しました。  
  
鍵が生成されているかは下記コマンドで確認できます。
```
gpg --list-keys
gpg --list-secret-keys
```
## 3 作成した鍵をexportして設定
鍵が生成されていることが確認できれば鍵をexportします。
```zsh
# nameには鍵作成時に入力した「本名」を入力します
gpg -o ./name.public.gpg --export name
gpg -o ./name.private.gpg --export-secret-key name
```
base64エンコードします。
```zsh
cat name.public.gpg | base64 | tr -d '\n' > name.public.gpg.base64
cat name.public.gpg.base64
```
コンソール上に出力された値を`terraform.tfvars`に設定します。
```hcl
pgp_key = "mQGiBGSDCcgRBA..."
```
## 4 Administrator権限のユーザーでterraform apply
```zsh
# Administrator権限のあるユーザーでアクセス
export AWS_ACCESS_KEY_ID=xxxx
export AWS_SECRET_ACCESS_KEY=xxxxxxx
aws sts get-caller-identity --query Account --output text

terraform plan
terraform apply
```