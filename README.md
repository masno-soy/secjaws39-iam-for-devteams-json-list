# secjaws39-iam-for-devteams-json-list

[IAMスペシャル！]Security-JAWS【第39回】 勉強会
開発チームにIAM管理の権限委譲をしていく方法を考える

## 資料URL
https://www.docswell.com/s/masno_soy/KYVJ89-2025-11-08-050406

## 📝 免責事項

本リポジトリのREADMEおよびJSONポリシーは、生成AIを活用して作成されています。

あくまで参考資料として公開しているものであり、実際の環境への適用は各自の責任において慎重に行ってください。本リポジトリの内容を使用したことにより生じたいかなる損害についても、作成者は一切の責任を負いかねます。


## 📌 概要

このリポジトリは、開発チームに対してIAM権限を安全に委譲するための実践的なJSONポリシーサンプル集です。

AWS Identity Center（IIC）のPermissionSetと、IAM Permissions Boundaryを組み合わせることで、以下を実現します：

- ✅ 開発チームが自分たちで必要なIAMロールを作成・管理できる
- ✅ セキュリティチームが定めた境界を超えられない
- ✅ チーム間でリソースが分離される（ABAC活用）
- ✅ 監査ログやセキュリティサービスは保護される

## 🗂️ ファイル構成

### 1. Permissions Boundary系

#### `IAM-DevRole-Boundary.json`
開発用ロールに付与するPermissions Boundaryポリシー

- **目的**: 開発者が作成するロールの権限上限を定義
- **許可範囲**: EC2, S3, Lambda, RDS, CloudWatch, DynamoDB など開発に必要なサービス
- **使い方**: 開発チームが作成するすべてのロールにこのBoundaryをアタッチ

```json
{
  "Effect": "Allow",
  "Action": ["ec2:*", "s3:*", "lambda:*", ...],
  "Resource": "*"
}
```

#### `IIC-PermissionSet-DevTeam-Boundary.json`
AWS Identity Center経由でログインする開発者に適用するBoundary

- **目的**: 開発者自身の権限上限を定義
- **保護対象**: Organizations, Billing, CloudTrail, GuardDuty, SecurityHub, Config等
- **特徴**: `NotAction`を使って、やっては困ることを明示的にブロック

```json
{
  "Effect": "Allow",
  "NotAction": ["organizations:*", "cloudtrail:Delete*", ...],
  "Resource": "*"
}
```

### 2. Boundary Protection系

#### `IIC-PermissionSet-DevRoleProtection.json`
Permissions Boundary自体を保護するポリシー

- **目的**: Boundaryポリシーの改変や、Boundary無しでのロール作成を防ぐ
- **機能1**: Boundaryポリシー自体の削除・変更を拒否
- **機能2**: ロール/ユーザー作成時にBoundaryの付与を強制

```json
{
  "Sid": "ProtectBoundaryPolicy",
  "Effect": "Deny",
  "Action": ["iam:DeletePolicy", "iam:CreatePolicyVersion", ...],
  "Resource": "arn:aws:iam::123456789012:policy/IAM-DevRole-Boundary"
}
```

### 3. ABAC (Attribute-Based Access Control) 系

#### `IIC-PermissionSet-IAMManage-ABAC.json`
開発チームのDevAdminがIAMリソースを管理するためのポリシー

- **目的**: チームごとに独立したIAM管理を実現
- **制御方法**: `aws:PrincipalTag/Team` と `aws:ResourceTag/Team` でマッチング
- **DevAdminのみ**: `aws:PrincipalTag/Role = "DevAdmin"` の条件付き
- **主な権限**:
  - ロール・ポリシーの作成（自分のTeamタグ付き）
  - Instance Profileの管理
  - 自分のチームが作成したリソースの管理・削除
  - 全チームのリソース参照（Read権限）

```json
{
  "Condition": {
    "StringEquals": {
      "aws:RequestTag/Team": "${aws:PrincipalTag/Team}",
      "aws:PrincipalTag/Role": "DevAdmin"
    }
  }
}
```

#### `IIC-PermissionSet-ResourceManage-ABAC.json`
開発チームがAWSリソースを管理するためのポリシー

- **目的**: 各チームが自分たちのリソースのみを作成・管理
- **対象サービス**: EC2, S3, Lambda, DynamoDB, RDS, SQS, SNS, ECS, ECR等
- **制御方法**: リソース作成時と操作時の両方で`Team`タグを確認

```json
{
  "Condition": {
    "StringEquals": {
      "aws:RequestTag/Team": "${aws:PrincipalTag/Team}"  // 作成時
    }
  }
},
{
  "Condition": {
    "StringEquals": {
      "aws:ResourceTag/Team": "${aws:PrincipalTag/Team}"  // 管理時
    }
  }
}
```

## 🏗️ アーキテクチャ概要

```
┌─────────────────────────────────────────────────────────┐
│          AWS Identity Center (IIC)                      │
│                                                         │
│  ┌─────────────────┐         ┌─────────────────┐      │
│  │  TeamA DevAdmin │         │  TeamB DevAdmin │      │
│  │  Tag: Team=A    │         │  Tag: Team=B    │      │
│  │  Tag: Role=     │         │  Tag: Role=     │      │
│  │       DevAdmin  │         │       DevAdmin  │      │
│  └────────┬────────┘         └────────┬────────┘      │
│           │                           │                │
└───────────┼───────────────────────────┼────────────────┘
            │                           │
            │ PermissionSet             │ PermissionSet
            │ 1. DevTeam-Boundary       │ 1. DevTeam-Boundary
            │ 2. DevRoleProtection      │ 2. DevRoleProtection
            │ 3. IAMManage-ABAC         │ 3. IAMManage-ABAC
            │ 4. ResourceManage-ABAC    │ 4. ResourceManage-ABAC
            │                           │
            ▼                           ▼
┌───────────────────────────────────────────────────────┐
│                  AWS Account                          │
│                                                       │
│  TeamA can create:                TeamB can create:  │
│  ┌──────────────┐                ┌──────────────┐   │
│  │ IAM Role     │                │ IAM Role     │   │
│  │ Tag: Team=A  │                │ Tag: Team=B  │   │
│  │ + Boundary   │                │ + Boundary   │   │
│  └──────────────┘                └──────────────┘   │
│  ┌──────────────┐                ┌──────────────┐   │
│  │ EC2/Lambda   │                │ EC2/Lambda   │   │
│  │ Tag: Team=A  │                │ Tag: Team=B  │   │
│  └──────────────┘                └──────────────┘   │
└───────────────────────────────────────────────────────┘
```

## 🔐 セキュリティのポイント

### 1. 多層防御
- **Boundary Level 1**: 開発者自身の権限（IIC-PermissionSet-DevTeam-Boundary）
- **Boundary Level 2**: 作成されるロールの権限（IAM-DevRole-Boundary）
- **Protection**: Boundary自体の保護（IIC-PermissionSet-DevRoleProtection）

### 2. 権限昇格の防止
- Boundaryポリシーの変更・削除を禁止
- ロール作成時にBoundaryの付与を強制
- PassRoleも自分のチームのリソースのみ

### 3. チーム間の分離
- ABACによるタグベースのアクセス制御
- 他チームのリソースは参照のみ可能
- 作成時と管理時の両方でタグを確認

## 💡 使い方

### ステップ1: Boundaryポリシーの作成
```bash
aws iam create-policy \
  --policy-name IAM-DevRole-Boundary \
  --policy-document file://IAM-DevRole-Boundary.json
```

### ステップ2: Identity CenterでPermissionSetを作成
1. AWS Identity Center コンソールへ
2. Permission sets → Create permission set
3. Custom permission setを選択
4. 上記JSONファイルをインラインポリシーとして追加
5. ユーザーにタグを付与: `Team=A`, `Role=DevAdmin`

### ステップ3: 開発チームがロールを作成
```bash
aws iam create-role \
  --role-name TeamA-LambdaExecutionRole \
  --assume-role-policy-document file://trust-policy.json \
  --permissions-boundary arn:aws:iam::123456789012:policy/IAM-DevRole-Boundary \
  --tags Key=Team,Value=A
```

## 📚 参考情報

- [AWS IAM Permissions Boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)
- [AWS ABAC (Attribute-Based Access Control)](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_attribute-based-access-control.html)
- [AWS Identity Center Permission Sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html)

## ⚠️ 注意事項

- ARNの `123456789012` はサンプルです。実際のアカウントIDに置き換えてください
- 本番環境に適用する前に、テスト環境で十分に検証してください
- 各組織のセキュリティポリシーに合わせてカスタマイズが必要です
- Boundaryポリシーは一度設定すると変更が難しいので、慎重に設計してください

