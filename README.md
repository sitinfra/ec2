# OpenTofuを使用してEC2インスタンスを作成する

このガイドでは、OpenTofuを使用してAWS上にEC2インスタンスを作成する手順を説明します。

## 前提条件

始める前に、次のソフトウェアがインストールされている必要があります。

*   **AWS CLI:** AWSコマンドラインインターフェイスは、AWSアカウントと対話するために使用されます。インストール手順は[こちら](https://aws.amazon.com/cli/)で確認できます。
*   **OpenTofu:** OpenTofuは、オープンソースのInfrastructure as Codeツールです。 [OpenTofuの公式サイト](https://opentofu.org/docs/intro/install/)からダウンロードできます。

また、EC2インスタンスとセキュリティグループを作成するために必要な権限を持つAWSアカウントとIAMユーザーも必要です。

## 設定

1.  **AWS CLIの設定:**
    認証情報を使用してAWS CLIを設定する必要があります。次のコマンドを実行し、プロンプトに従って設定します。
    ```bash
    aws configure
    ```
    AWSアクセスキーID、シークレットアクセスキー、デフォルトリージョン、デフォルトの出力形式を求められます。

2.  **SSHキーペアの作成:**
    EC2インスタンスに接続するには、SSHキーペアが必要です。お持ちでない場合は、AWS EC2コンソールの「キーペア」で作成できます。キーペアに「labsuser」という名前を付け、秘密キーファイル（`labsuser.pem`）をダウンロードします。 `.pem`ファイルは、ホームフォルダの`.ssh`ディレクトリなど、安全な場所に配置してください。

## デプロイ

1.  **OpenTofuの初期化:**
    このディレクトリでターミナルを開き、次のコマンドを実行してOpenTofuを初期化し、必要なプロバイダーをダウンロードします。
    ```bash
    tofu init
    ```

2.  **デプロイの計画:**
    次のコマンドを実行して、OpenTofuが作成するリソースを確認します。
    ```bash
    tofu plan
    ```

3.  **設定の適用:**
    次のコマンドを実行して、EC2インスタンスとセキュリティグループを作成します。
    ```bash
    tofu apply -auto-approve
    ```

## EC2インスタンスへの接続

`tofu apply`コマンドが完了したら、SSHを使用してEC2インスタンスに接続できます。

1.  **パブリックIPアドレスの取得:**
    インスタンスのパブリックIPアドレスは、`tofu state show aws_instance.example`コマンドの出力、または`terraform.tfstate`ファイルで確認できます。

2.  **SSHを使用して接続:**
    次のコマンドを使用してインスタンスに接続します。 `<public_ip_address>`をインスタンスの実際のパブリックIPアドレスに置き換え、`.pem`ファイルへのパスが正しいことを確認してください。
    ```bash
    ssh -i /path/to/your/labsuser.pem ubuntu@<public_ip_address>
    ```
    たとえば、IPアドレスが`34.226.210.83`で、キーが`~/.ssh/labsuser.pem`にある場合、コマンドは次のようになります。
    ```bash
    ssh -i ~/.ssh/labsuser.pem ubuntu@34.226.210.83
    ```

## クリーンアップ

OpenTofuによって作成されたすべてのリソースを破棄するには、次のコマンドを実行します。

```bash
tofu destroy -auto-approve
```

これにより、EC2インスタンスとセキュリティグループが削除されます。