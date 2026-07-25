# EQIS-1 Data Viewer (仮)

EQIS-1震度計観測データ波形化・解析用Webアプリ<br>
※Claude Codeによって作成されています<br>
<br>
<b>Github Pages: https://01s0cam.github.io/EQIS-1-Data-Viewer-Test/ </b>

## 概要

EQIS-1の加速度データが保存されたCSVを読み込んでPGA,PGD,PGV,計測震度を計算し、加速度等の波形化をします。<br>
フォーマットが限定されている上、EQIS-1の公開ファームウェアやアプリに記録設定機能がないため、一般の利用は想定しておりません。(見つけていただいた方には申し訳ないです。あくまで個人用です...)<br>
<br>
※ご利用になりたい場合はご自身で<b>EQIS-1からの観測データをフォーマットに合わせて保存</b>できるよう設定をお願いします。

## CSV対応フォーマット
`Timestamp`, `X`, `Y`, `Z`<br>
`yyyy/MM/dd HH:mm:ss.ff`、`0.00`, `0.00`, `0.00`<br>
...<br>

もしご利用になられる場合はファイルの変換や出力形式の変更をお願いします。

## 動作イメージ
<img width="1148" height="846" alt="Image" src="https://github.com/user-attachments/assets/7855d496-abb5-43db-838b-addea3b725e7" />
