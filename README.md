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

PIT-ийн эхний тайлангийн SURVIVED мутантуудын хүснэгт, ангилал, үндэслэлийг дараагийн commit-д оруулна.

## B. Тестүүдийг хүчтэй болгох

### B1 — Assertion-ууд

Хийх зүйл, PIT үр дүнг энэ хэсэгт нэмнэ.

### B2 — Заагийн тестүүд

Хийх зүйл, PIT үр дүнг энэ хэсэгт нэмнэ.

| Хэмжилт | PIT үр дүн | Үр дүнгийн файл |
|---|---:|---|
| Эхлэл | 17/63 (27%) | `results/pit-start.txt` |
| B1 | — | `results/pit-B1.txt` |
| B2 | — | `results/pit-B2.txt` |

## C. PIT-гүй гар мутаци

Гар мутацийн үр дүнг энд нэмнэ.

## Дүгнэлт

Эцсийн туршилтын дараа 6–8 өгүүлбэрээр дүгнэнэ.
