---
name: pdfium-nonembedded-font-garbles
description: 原本の PDF を pypdfium2 で絵にすると、埋め込まれていない書体(MSGothic の Type0・Identity-H)の字が化ける(112 本中 64 本)。図を絵にする時は PyMuPDF を使い、実の写しを目で見て確かめる
metadata:
  type: feedback
---

2026-12-20 の S0-c の作り手の確かめで、実の回の図の字が「&$%H」のように化けていた(S0-c の 6 問)。字の層(pdfplumber)は正しいので、check・crop_overlap・合成の見本(道具の作った PDF は書体を埋め込む)・agy の点検のどれでも見つからなかった。描く道具を PyMuPDF(fitz)に替えて直した(ckb_s0c_build.py 8602f142c)。

**Why:** 描く道具の書体の当て方の違い。機械の数えは座標と字の層しか見ない。

**How to apply:** 原本の PDF を絵にする時は PyMuPDF を使う。実の回は配る前に、全部の問いの写しを私有の置き場に撮って目で見る(C26)。資料の字と問いの字が合うかを見る。合成の見本だけで「見える」と言わない。関連 [[synthetic-fixture-hides-rewrite-defects]]・[[r411-equipment-layers-ckb]]。
