# Slack Activity Collector

Slack Web上の自身の業務活動に関連する会話を、許可された環境で収集し、JSONとして蓄積するためのプロジェクトです。

## Architecture

Chrome Extension (Manifest V3) → authenticated Google Apps Script Web App → Google Drive.

定期検索、関連スレッド取得、差分取得と未取得期間の補完を採用します。Slack App登録、非公開APIの直接利用、認証情報の抽出、Slackへの投稿は対象外です。

## Status

基本設計 v0.2.0 は Human Owner 承認済み。実装・PoCは未開始です。実データの取得・保存には組織の許可が必要です。

- [基本設計書](docs/superpowers/specs/2026-12-17-slack-activity-collector-design.md)

会社固有の識別子、Endpoint、認証情報、実際の会話データを公開リポジトリに含めないでください。
