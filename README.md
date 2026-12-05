# LEXI-CHAT

*Türkçe metin [aşağıdadır](#türkçe).*

**A Turkish word-guessing game with a conversational AI host**, inspired by the
Turkish TV quiz show *Kelime Oyunu*. The player guesses words from definitions
while a chatty host, modelled on the show's presenter Ali İhsan Varol, gives
hints, comments on guesses and keeps the pressure on. Beyond being fun, the game
is meant as a playful way to practise vocabulary.

Built as a course project for **LING 360** (computational linguistics). This
repository is a fork of [fmuge1/Ling360-Lexichat](https://github.com/fmuge1/Ling360-Lexichat).

▶️ **[Watch a gameplay video](https://www.youtube.com/watch?v=9jmTaclAfTE)**. The
host's voice and video in it are not part of the program.

## How it works

The host combines classic NLP tools with a large language model:

| component | used for |
|---|---|
| **GPT-3.5 Turbo** (OpenAI API) | the host's personality (prologue, reactions to guesses), plus hints on each word's origin and whether it is a compound, and example sentences |
| **Zemberek** (Turkish morphology) | finding word stems, so the target word is recognised in example sentences whatever its suffixes |
| **Turkish WordNet** (StarlangSoftware) | synonym and part-of-speech hints, and more example sentences |
| **Edit distance** | "you're close" hints for guesses that are nearly right |
| **Güncel Türkçe Sözlük** (`gts.json`) | dictionary meanings and example sentences |
| **NLTK** | tokenising the player's messages |

## Rules

- **14 questions**: two words each of 4 to 10 letters, in **5 minutes** in total.
- Each letter is worth **100 points**, so the maximum score is **9,800**.
- Type **`h`** to reveal a letter. Each revealed letter costs 100 points on that
  word.
- Use the message box to ask the host about the word or to try guesses. Depending
  on your guesses and score, the host may give extra hints.
- When you think you know the answer, type **`bb`** to stop the clock, then enter
  your answer in the box that opens.
- The game ends after 14 questions or when time runs out, and your total score is
  shown.

> You *can* trick, confuse and break the host, but please remember that one day
> it might break you too.

## Running it

The game is designed for **Google Colab** (it reads its data from `/content/`
and uses Colab's display tools).

1. Open `Lexichat_Game.ipynb` in Colab. `lexichat_game.py` is the same code as a
   plain script.
2. Upload these files to `/content/`:
   - the question files `4.letters.txt` … `10.letters.txt`
   - the dictionary file `gts (1).json`
   - `datakey.json` with **your own** OpenAI API key:
     ```json
     {"OPENAI_API_KEY": "your-key-here"}
     ```
     Alternatively, comment out the `datakey.json` block at the top of the code and
     paste your key into the line marked for it.
3. Install the dependencies:
   ```sh
   pip install "openai<1" nltk zemberek-python editdistance pandas NlpToolkit-WordNet
   ```
   The code uses the pre-1.0 `openai` API (`openai.ChatCompletion`).
4. Run all cells, then call **`run()`** (the last function) to start the game.

## Contributors

Fatma Müge Akcan · Nurullah Ertaş · Stenai Nuh

## References

- [word-game](https://github.com/arasgungore/word-game): a similar word-game project, the source of the question `.txt` files
- [guncel-turkce-sozluk](https://github.com/ogun/guncel-turkce-sozluk): a comprehensive Turkish dictionary, the source of `gts.json`
- [zemberek-python](https://github.com/loodos/zemberek-python): the Python port of Zemberek, an NLP library for Turkish
- [TurkishWordNet-Py](https://github.com/StarlangSoftware/TurkishWordNet-Py): the Turkish WordNet by StarlangSoftware

Many thanks to their authors.

---

## Türkçe

**LEXI-CHAT**, basit doğal dil işleme teknikleri ve yapay zekâ modeli ChatGPT-3.5
Turbo ile desteklenmiş bir kelime tahmin oyunudur. Kullanıcıya gerçek bir
sunucuyla konuşuyormuş hissi vermek ve karşılıklı iletişime dayalı, daha keyifli
bir oyun sunmak amaçlanmıştır. Sunucunun konuşma dili, "Kelime Oyunu" yarışmasının
sunucusu Ali İhsan Varol'a benzetilmiştir. Eğlencenin yanı sıra oyunun, dil
becerilerini geliştirmek için etkili bir yöntem olabileceği öngörülmüştür.

▶️ **[Örnek oyun videosu](https://www.youtube.com/watch?v=9jmTaclAfTE)**. Videodaki
sunucu sesi ve görüntüsü programa dahil değildir.

### Oyun kuralları

- 4 harfliden 10 harfliye kadar her uzunluktan iki kelime olmak üzere toplam
  **14 soru** ve **5 dakika** süre vardır.
- Her harf **100 puan** değerindedir; alınabilecek en yüksek puan **9800**'dür.
- Harf almak için **`h`** yazın. Açılan her harf, o kelimenin puanından 100 puan
  düşürür.
- Mesaj kutusundan kelimeyle ilgili ek bilgi isteyebilir ve tahminlerinizi
  yazabilirsiniz. Sunucu, tahminlerinize ve puan durumunuza göre ek ipuçları
  verebilir.
- Cevabınızdan eminseniz önce **`bb`** yazarak süreyi durdurun, sonra açılan
  kutuya cevabınızı yazın.
- 14 soru bittiğinde ya da süre dolduğunda oyun sona erer ve toplam puanınız
  gösterilir.

> Sunucuyu kandırabilir, hata yaptırabilir ve bozabilirsiniz; ama bir gün onun da
> sizi kırabileceğini unutmayın.

### Kurulum ve kullanım

Oyun **Google Colab** için hazırlanmıştır.

1. `Lexichat_Game.ipynb` dosyasını Colab'da açın.
2. Şu dosyaları `/content/` dizinine yükleyin: `4.letters.txt` … `10.letters.txt`
   soru dosyaları, `gts (1).json` sözlük dosyası ve **kendi** OpenAI API
   anahtarınızı içeren `datakey.json` (`{"OPENAI_API_KEY": "anahtarınız"}`).
   İsterseniz koddaki ilgili satıra anahtarınızı doğrudan da yapıştırabilirsiniz.
3. Gerekli paketleri kurun (yukarıdaki `pip install` komutu).
4. Tüm hücreleri çalıştırın ve oyunu başlatmak için en alttaki **`run()`**
   fonksiyonunu çağırın.

### Katkıda bulunanlar

Fatma Müge Akcan · Nurullah Ertaş · Stenai Nuh

### Kaynaklar

Soru dosyaları [word-game](https://github.com/arasgungore/word-game), sözlük
dosyası [guncel-turkce-sozluk](https://github.com/ogun/guncel-turkce-sozluk)
projesinden alınmıştır; Türkçe dil işleme için
[zemberek-python](https://github.com/loodos/zemberek-python) ve
[TurkishWordNet-Py](https://github.com/StarlangSoftware/TurkishWordNet-Py)
kullanılmıştır. Bu projelerin geliştiricilerine teşekkür ederiz.
