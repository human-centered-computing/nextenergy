[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextEnergy

**状況：計画とリポジトリのひな型のみ。実装、デプロイ、研究成果、調達の実績を示すものではありません。初回パイロットは機関と倫理の承認を前提にハラン大学を予定し、まず合成データを用い、その後農業者に任意参加を呼びかけます。**

## 目的
学内の建物や農場で共用するエネルギー管理・研究サービス。太陽光発電の監視から始める。

## 構成と対象範囲
太陽光設備と電力量計のモデル、発電・輸入・輸出・消費・蓄電状態、エネルギー収支と発電量、予測、出力異常、保守および費用のシナリオ。

## 議論・研究上の問い
- インバーターと計器の測定値を、所在地に基づく PVGIS の推定、気象情報、不確実性と突き合わせられるか。
- 費用を転嫁したり信頼性を損なったりせず、自家消費率と有用な生産量あたりのエネルギー消費を改善する施策は何か。
- モジュールの汚れ、日陰、気象、設備故障を区別するためにどんな根拠が必要か。

## 境界と責任
エネルギー指標とシナリオを担当。NextIoT はテレメトリと安全な指令チャネル、NextGeo は敷地情報、NextVision は承認済みの視覚的証拠、NextAI は API 経由で任意のモデルを提供する。無承認の系統運用、料金の保証、蓄電池の操作、電気工学的な認証は行わない。

## 最初のマイルストーン案
キャンパスと農場各1か所を対象に合成の太陽光発電設備と消費電力量計を用意する。kW、kWh、日次収支、模擬アラームを読み取り専用画面に表示し、予報と実測を明確に区別する。

## 評価と受け入れ基準の案
合成データの kWh 収支が丸め誤差1%以内で一致すること。欠測をゼロと見なさず明示し、保留した日で予測 MAE を持続性予測と比較する。単位当たりの kWh と節約量は、想定収益ではなく確認済みの基準に照らして測定する。

## 設計上の依存先（実行時の連携ではない）
[NextIoT](https://github.com/human-centered-computing/nextiot) · [NextGeo](https://github.com/human-centered-computing/nextgeo) · [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextAI](https://github.com/human-centered-computing/nextai) · [NextVision](https://github.com/human-centered-computing/nextvision) · [NextReport](https://github.com/human-centered-computing/nextreport) · [NextNotify](https://github.com/human-centered-computing/nextnotify) · [NextRole](https://github.com/human-centered-computing/nextrole)

**想定利用先:** [NextAgro](https://github.com/human-centered-computing/nextagro) · [NextWater](https://github.com/human-centered-computing/nextwater)

## 関連する取り組みと参考資料
- 独立した製品リポジトリ: [NextEnergy](https://github.com/human-centered-computing/nextenergy)
- 正本となる分析: [NENERGY-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextEnergy/ANALYSIS.md)
- 研究の議論: [NextAgora / NextEnergy](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-energy)
- フレームワーク仕様: [NextEnergy](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextEnergy)

関連する文書のプルリクエストが一通りレビュー・マージされた後、main の正本へのリンクが利用可能になります。

**参考資料（2026-12-06に確認。候補であり承認済みの版ではない）:**
- [SunSpec Modbus](https://sunspec.org/modbus/)
- [SunSpec specifications](https://sunspec.org/specifications/)
- [JRC PVGIS user manual](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/using-pvgis-5/pvgis-5-user-manual_en)

実装前に、責任を負うメンテナーと独立したレビュアーを記録します。AI の支援を利用して作成しました。研究上の問いと受け入れ目標は提案であり、研究結果ではありません。

HCC のソフトウェアの既定ライセンスは AGPL-3.0 です。モデル、データセット、取り込む素材には別のライセンスや許可が適用される場合があります。第三者のコードやデータは複製していません。
