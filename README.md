# Spring Native + AWS Lambda (Java 11)

## プロジェクト概要

Spring Cloud Function を GraalVM native-image でコンパイルし、  
AWS Lambda カスタムランタイム（bootstrap）として実行することでコールドスタートを大幅削減するデモ。  
AWS CodeBuild + SAM による CI/CD パイプラインを構築。

## 技術スタック

- **言語**: Java 11 (GraalVM CE 22.2)
- **フレームワーク**: Spring Boot 2.7 + Spring Cloud Function 3.x
- **AOTコンパイル**: GraalVM native-image
- **実行基盤**: AWS Lambda (custom runtime)
- **CI/CD**: AWS CodeBuild (buildspec.yml)
- **デプロイ**: AWS SAM (template.yaml)

## 担当内容

- Spring Cloud Function を使った Lambda ハンドラ実装
- GraalVM native-image ビルド環境構築（CodeBuild）
- Lambda カスタムランタイム（bootstrap）パッケージング
- SAM テンプレート定義

## 核心技術ポイント

JVM起動によるコールドスタート問題を、GraalVM AOTコンパイルにより  
ネイティブバイナリ化することで解決。Lambda SnapStart と比較した  
メリット（ポータビリティ）と課題（ビルド時間・リフレクション制約）を把握。

## 面接話術

> 「Spring BootアプリをGraalVM native-imageでコンパイルし、AWS Lambdaのカスタムランタイムとして  
> 実行することでコールドスタートを数百ms以下に抑える構成を実装しました。  
> CodeBuildでGraalVMのインストールからネイティブビルド、Lambdaへのデプロイまでを自動化しています。」

## 保留コードファイル一覧

| ファイル | 内容 |
|---|---|
| 01_buildspec.yml | CodeBuild ビルド定義（GraalVM native-imageビルド）|
| 02_ExampleFunction.java | Spring Cloud Function Lambda ハンドラ |
