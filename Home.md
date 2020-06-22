

Welcome to the aptamCORE (aptamer Clustering Organizing, Really Efficiently) wiki!

# 概要
SELEX 法のような、塩基配列の濃縮を目的とした複数回の実験を行うプロトコルにおいて、NGS により出力された配列データを処理し、可視化するアプリケーション。

* FASTQ ファイルの読み込み
* クオリティによるフィルタリング、FLASH2 を用いたペアエンドのマージ
* CD-HIT-EST を用いたクラスタリング
* クラスタ内に含まれる配列の確認
* リード数をカウントし、棒グラフで可視化
* 各ラウンドにおける共通クラスターの存在を Venn 図で可視化


# 使用法

## 設定の変更
<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/settings.png" width="400px">

メニュー左の aptamCORE をクリックし、プルダウンメニューから Settings をクリックしてください。


<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/preferences_views.png" width="400px">  

Views セクションではテーブルに表示されるカラムの選択や、配列数の変更を行えます。


<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/preferences_compare.png" width="400px">  

Compare セクションでは、Compare 画面において表示されるグラフの数を変更できます。

<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/preferences_color.png" width="400px">  

Color セクションでは、塩基の背景色を変更できます。


## 解析
<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/home.png" width="400px">  

開始画面で New Analysis をクリックしてください。


<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/new.png" width="400px">  

任意の名前を入力し、保存ボタンをクリックしてください。
ここで入力した **ファイル名（.db）** という sqlite 用ファイル、および **ファイル名（.db）-開始時刻** という名前の中間ファイル保存用フォルダが作成されます。



<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/parameters.png" width="400px">  

解析条件を設定してください。Save As Preset ボタンで、現在入力中のパラメータを保存できます。default という名前で保存すると、毎回開始時に読み込まれます。


<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/d_an_d.png" width="400px">  

青い四角をクリック、エクスプローラーからドラッグアンドドロップ、File メニューから Add Dataset で、Fastq ファイルを指定してください。fq.gz, fastq.gz, fq.gz, fastq.gz が読み込めます。



<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/paired_end.png" width="400px">  

ペアエンドのデータを入力とする場合は青い四角の下のラジオボタンで変更してください。



<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/d_an_d2.png" width="400px">  
<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/d_an_d3.png" width="400px">  

順番が違っている場合はドラッグアンドドロップで変更してください。



<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/d_an_d4.png" width="400px">  

ファイルを全部指定し終わったら、左の Analyze ボタンを押してください。



<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/analyzing.png" width="400px">  

計算が始まります。



<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/result.png" width="400px">  

このような画面になると正常に処理が完了しています。何も表示されない場合、パラメータの設定を見直してください。回転の画面から変化しない場合は、どこかでエラーが起きている可能性があります（何のエラーメッセージもない場合、状況説明等を添えて Issues に問題を投稿してください）。


## 結果の確認

### Information パネル
<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/information.png" width="400px">  

左の Information ボタンを押すと、処理条件と結果の要約をかくにんすることができます。
 - Processed Sequences：入力になった FASTQ に含まれていたリードの数
 - Accepted Sequences：リード用フィルタを通過したリードの数
 - Rejected Sequences：リード用フィルタを通過できなかったリードの数
 - Accepted Clusters：クラスター用フィルタを通過したクラスターの数
 - Accepted Cluster Sequences：クラスター用フィルタを通過したクラスターに含まれるリードの数
 - Rejected Clusters：クラスター用フィルタを通過できなかったクラスターの数
 - Rejected Clusters' Sequences：クラスター用フィルタを通過できなかったクラスターに含まれる配列の数

Paired End のデータを使用した場合にのみ表示されるデータ
 - Merged Fastq：中間ファイル出力フォルダ以下にできる、マージ後の FASTQ
 - Fastq File1：マージに使用された FORWARD リードの FASTQ
 - Fastq File2：マージに使用された REVERSE リードの FASTQ
 - Merged Reads：マージされたリードの数
 - Not Merged Reads (Forward)：マージされなかった FORWARD リードの数
 - Not Merged Reads (Reverse)：マージされなかった REVERSE リードの数





### Families パネル
<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/families_member.png" width="400px">  

左の Families ボタンを押すと、クラスターを代表する配列を確認することができます。左上の members ラジオボタンをオンにすると、クラスター内の他の配列が確認できます。



<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/families_compare.png" width="400px">  

左上の Compare ラジオボタンをオンにすると、ラウンドごとのクラスターの大きさを確認することができます。Comprare パネルの情報も参照して下さい。


### Sequences パネル
<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/sequences.png" width="400px">  

左の Sequences ボタンを押すと、各ラウンド（FASTQ ファイル）に含まれる配列を確認できます。ラウンドごとの配列数を確認することもできます。Comprare パネルの情報も参照して下さい。


### Compare パネル
<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/compare.png" width="400px">  

左の Compare ボタンを押すと、ラウンドごとのクラスターの大きさを一覧することができます。ラジオボタンで、棒グラフに使用する値の変更ができます。
 - Cluster Representative：クラスターの代表配列を走査し、そのクラスターに含まれる全配列数を使用します。
 - Cluster Members：クラスターを構成する全配列を走査し、ある配列が含まれるクラスター内に含まれる全配列数を使用します。
 - Sequences：ある配列の数を使用します。



### Venn パネル
<img src="https://github.com/lifematics/aptamCORE/blob/wiki/wiki_images/compare.png" width="400px">  

左の Venn ボタンを押すと、各ラウンド（FASTQ ファイル）において、同じクラスターが存在するか、存在しないかを示す Venn 図を表示します。現在代表配列のみを比較しています。具体的にどのようなクラスターが含まれるかは Export して確認します。
