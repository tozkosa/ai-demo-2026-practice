# 土木とAIを試す研究室体験 2026

気になるデモを1本選び、Google Colabで試してください。提出するのは **結果1点と短い感想** です。

| デモ | やってみること |
| --- | --- |
| [① 橋の画像分類](https://colab.research.google.com/github/tozkosa/ai-demo-2026-practice/blob/main/1_image_classification.ipynb) | 錦帯橋の全景と下から撮った写真で試し、その後に自分で写真を選ぶ |
| [② 横断歩道の歩行者検出](https://colab.research.google.com/github/tozkosa/ai-demo-2026-practice/blob/main/2_yolo_demo.ipynb) | 検出枠が付いた人と、付かなかった人を見る |
| [③ 橋梁点検調書の文章生成](https://colab.research.google.com/github/tozkosa/ai-demo-2026-practice/blob/main/3_text_generation.ipynb) | 架空の観察メモを入力し、所見の続きを書かせる |
| [④ ダム写真のキャプション](https://colab.research.google.com/github/tozkosa/ai-demo-2026-practice/blob/main/4_image_captioning.ipynb) | AIの英語の説明文に、堤体や水面が出てくるかを見る |
| [⑤ 都市の画像生成](https://colab.research.google.com/github/tozkosa/ai-demo-2026-practice/blob/main/5_image_generation.ipynb) | 街路樹や自転車レーンなどを指定して、通りの画像を作る |

## Colabで開いて実行する

1. 表からデモを1本選び、デモ名をクリックします。Colabでノートブックが開きます。ログインを求められたら、実習で使うGoogleアカウントでログインします。
2. 画面上部の **「ドライブにコピー」(Copy to Drive)** をクリックします。ボタンが見つからない場合は、**「ファイル」→「ドライブにコピーを保存」(File → Save a copy in Drive)** を選びます。自分のGoogleドライブに保存されたコピーが開きます。以降はそのコピーで作業します。
3. **③はGPU推奨、⑤はGPU必須です。** セルを実行する前に下の手順でGPUを選びます。①・②・④はそのまま進めます。
4. **①・②・④を選んだ人は**、画面左側のフォルダアイコンを押し、写真をファイル欄にドラッグ＆ドロップします。コードの `image_name` を、ファイル欄に表示された写真の名前に合わせます。
5. 上から順に、各コードセルの左側にある **▶** を押します。各セルの処理が終わってから次のセルに進みます。

## ③・⑤でGPUを選ぶ

1. 上部メニューの **「ランタイム」→「ランタイムのタイプを変更」(Runtime → Change runtime type)** を開きます。
2. **「ハードウェア アクセラレータ」(Hardware accelerator)** で **T4 GPU** が表示されていれば選び、**「保存」(Save)** を押します。
3. ノートブックに戻り、最初のコードセルから順に実行します。GPUが使えない場合、③はCPUでも実行できますが、文章が出るまで時間がかかることがあります。⑤を選んだ人は、①〜④から別のデモを選んでください。
