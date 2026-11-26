# Lab 11 — PIT Mutation Testing

**Оюутан:** О.Шинэбаяр  
**Оюутны код:** B232270023

## Орчны хувилбар

`java -version`:

```text
openjdk version "17.0.20.1" 2026-08-18
OpenJDK Runtime Environment Temurin-17.0.20.1+1 (build 17.0.20.1+1)
OpenJDK 64-Bit Server VM Temurin-17.0.20.1+1 (build 17.0.20.1+1, mixed mode, sharing)
```

`mvn -version`:

```text
Apache Maven 3.10.0 (c43a36b8d67be7e0805a411bc0898af1a51f5472)
Maven home: C:\Users\newtech\Documents\ChatGPT\Turshilt\lab10-tools\apache-maven-3.10.0
Java version: 17.0.20.1, vendor: Eclipse Adoptium, runtime: C:\Program Files\Eclipse Adoptium\jdk-17.0.20.101-hotspot
Default locale: en_US, platform encoding: Cp1252, time zone: Asia/Ulaanbaatar
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

## Эхний хэмжилт

Эхний тестийн багц JaCoCo-гоор **25/25 мөр (100%)**, **38/41 салаа** хамарсан. PIT нийт **63 мутант** үүсгэж, ердөө **17-г устгасан (27%)**; бүх мутант хамрагдсан ч assertion-ууд тодорхой үр дүн шалгахгүйгээс 46 нь амьд үлджээ. Иймээс кодоор дайрсан мөр, салааны тоо өндөр байх нь буруу үр дүнг тест барина гэсэн баталгаа биш.

JaCoCo: `results/jacoco-start.csv`, `results/mvn-verify-start.txt`  
PIT: `results/pit-start.txt` — `>> Generated 63 mutations Killed 17 (27%)`

![JaCoCo-ийн эхний хэмжилт: мөр ба салааны хамралт](results/jacoco-start.svg)

## A. Амьд мутантуудын ангилал

PIT-ийн эхний тайлангийн SURVIVED мутантуудыг мөрөөр бүлэглэв. Нэг мөрийн баганад тухайн мөр дээр тайланд гарсан бүх амьд мутацийн төрлийг жагсаасан.

| Мөр | PIT-ийн амьд мутаци | Ангилал | Арга хэмжээ |
|---:|---|---|---|
| 20 | `changed conditional boundary` (2) | Тест дутуу | 0, 100 зөвшөөрөгдөх хил болон гаднах утгуудыг шалгах |
| 23 | `replaced return value`; `changed conditional boundary`; `removed conditional` true/false | Тест дутуу | Яг A гаралт, 90/89.99 заагийг шалгах |
| 24 | `removed conditional` true/false; `changed conditional boundary`; `replaced return value` | Тест дутуу | Яг B гаралт, 80/79.99 заагийг шалгах |
| 25 | `removed conditional` true/false; `replaced return value`; `changed conditional boundary` | Тест дутуу | Яг C гаралт, 70/69.99 заагийг шалгах |
| 26 | `removed conditional` false/true; `replaced return value`; `changed conditional boundary` | Тест дутуу | Яг D гаралт, 60/59.99 заагийг шалгах |
| 27 | `replaced return value` | Тест дутуу | Яг F гаралтыг шалгах |
| 36 | `Changed switch default to be first case` | Тест дутуу | GPA switch-ийн F дүнг яг шалгах |
| 38, 40 | `Replaced double addition with subtraction` (B, D) | Тест дутуу | B ба D дүнгийн голчийг яг шалгах |
| 44 | `replaced double return with 0.0d` | Тест дутуу | Нэг болон олон дүнгийн GPA-г яг шалгах |
| 48 | `changed conditional boundary` (2); `removed conditional` | Тест дутуу | GPA 0, 4 болон кредит 0 хүчинтэйг шалгах |
| 51 | `removed conditional` equality check true/false | Тест дутуу | Өндөр GPA, кредиттэй зөрчилтэй тохиолдолд 0 буцсаныг шалгах |
| 52 | `replaced int return with 0`; `changed conditional boundary` (2); `removed conditional` true/false | Тест дутуу | 3.8/15 босго болон бүрэн тэтгэлгийн дүнг шалгах |
| 53 | `replaced int return with 0`; `changed conditional boundary` (2); `removed conditional` true/false | Тест дутуу | 3.4/12 босго болон хэсэгчилсэн тэтгэлгийн дүнг шалгах |
| 54 | `replaced int return with 0`; `changed conditional boundary`; `removed conditional` true/false | Тест дутуу | 3.0 босго дээр 50, доош 0 гэдгийг шалгах |

Эдгээр мутаци бодит гаралт эсвэл зөвшөөрөгдөх хил дээрх зан үйлийг өөрчилдөг тул аль нь ч equivalent биш, сул assertion эсвэл дутуу заагийн тестээс амьд үлдсэн. PIT-ийн HTML тайланд нэг кодын мөрөнд хэд хэдэн мутант бичигдсэн учраас хүснэгтэд төрлөөр нь нэгтгэсэн; нийлбэр нь **46 амьд мутант**.

## B. Тестүүдийг хүчтэй болгох

### B1 — Assertion-ууд

`assertNotNull` болон зөвхөн муж шалгасан `assertTrue`-ийг яг хүлээгдсэн гаралтын `assertEquals`-ээр сольсон. `letterGrade`-ийн A–F, GPA-ийн 3.5/1.5/0, scholarship-ийн 100/70/50/0/0 үр дүнг шууд шалгадаг болсон. PIT-ийн score эхний **17/63 (27%)**-аас **45/63 (71%)** болж өсөж, 18 мутант амьд үлдсэн (`results/pit-B1.txt`).

### B2 — Заагийн тестүүд

90/89.99, 80/79.99, 70/69.99, 60/59.99, 0, 100 онооны зааг; GPA switch-ийн A, B, C, D, F дүн; scholarship-ийн 3.8/15, 3.4/12, 3.0 хил болон хүчинтэй оролтын 0 ба 4 GPA, 0 кредитийг шалгах тест нэмнэ.

| Хэмжилт | PIT үр дүн | Үр дүнгийн файл |
|---|---:|---|
| Эхлэл | 17/63 (27%) | `results/pit-start.txt` |
| B1 | 45/63 (71%) | `results/pit-B1.txt` |
| B2 | — | `results/pit-B2.txt` |

## C. PIT-гүй гар мутаци

Гар мутацийн үр дүнг энд нэмнэ.

## Дүгнэлт

Эцсийн туршилтын дараа 6–8 өгүүлбэрээр дүгнэнэ.
