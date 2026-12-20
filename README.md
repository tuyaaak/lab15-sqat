# Лаборатори №15 — Git workflow, PR review ба CI

**Овог нэр:** С.Туяацэцэг

**Оюутны код:** B210910804

## Ашигласан орчин

```text
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment (build 17.0.21.1+2-1-22.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 17.0.21.1+2-1-22.04.1-Ubuntu, mixed mode, sharing)
[1mApache Maven 3.6.3[m
Maven home: /usr/share/maven
Java version: 17.0.21.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-17-openjdk-amd64
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "5.15.146.1-microsoft-standard-wsl2", arch: "amd64", family: "unix"
```

Гаралтыг `results/versions.txt`-д хадгалсан. Орчин: Windows дээрх WSL2 (Ubuntu 22.04).

## Хэсэг 1. Хамгаалагдсан main

Public репо `lab15-sqat`-д starter төслийг анхны commit-оор оруулж, Actions дээр `ci` ногоон болохыг хүлээсний дараа ruleset тохируулсан.

| Тохиргоо | Утга |
| --- | --- |
| Ruleset нэр, Enforcement | `protect-main`, Active |
| Target | `main` (default branch) |
| Require a pull request before merging | Идэвхтэй, Required approvals = 0 (ганцаараа ажилласан, GitHub авторыг өөрийн PR-ыг approve хийлгэдэггүй) |
| Require status checks to pass | `build` |
| Require branches to be up to date before merging | Идэвхтэй |
| Block force pushes | Идэвхтэй |
| Bypass list | Хоосон |

`main` дээр шууд commit хийж push хийхэд GitHub татгалзсан:

```text
GH013: Repository rule violations found for refs/heads/main.
```

Бүтэн гаралт: `results/direct-push-rejected.txt`. Дараа нь `git reset --hard origin/main`-ээр локал commit-оо буцаасан. Main хамгаалагдсан болсон тул `results/` болон README-ийн бүх өөрчлөлт зөвхөн PR-аар орсон.

## Хэсэг 2. PR #1: multiply, divide

PR #1: https://github.com/tuyaaak/lab15-sqat/pull/1

`Calculator`-д `multiply` ба `divide`-ыг нэмсэн. `divide` нь `b == 0` үед `IllegalArgumentException` шиддэг. PR-ын тайлбарыг ЮУ / ЯАГААД / ХЭРХЭН тестэлсэн гэсэн гурван хэсэгтэй бичсэн. Тест: multiply-д 3 (эерэг, 0, сөрөг), divide-д 3 (энгийн, `divide(-7, 2) == -3`, 0-д хуваахад `assertThrows`). Локал нотолгоо: `results/mvn-verify-pr1.txt`.

## Хэсэг 3. Review

Хамтрагчгүй тул нөөц хувилбараар явсан. PR #1-ээ нээснээс хойш 1 цагаас илүү завсарлаад өөрийн PR-ыг `review-checklist.md`-ийн 6 чиглэлээр "өөр хүний нүдээр" шалгаж, Files changed хэсэгт мөр дээр нь inline сэтгэгдэл бичсэн. Мөн AI туслахад diff-ээ өгч review хийлгэсэн (`review-ai.md`).

### Миний олдворууд

| Олдвор | Checklist-ийн чиглэл | Авторын хариу |
| --- | --- | --- |
| `multiply`: int үржвэр хэтэрвэл чимээгүй эргэж буруу утга буцаана | Зөв байдал | Няцаасан: даалгаварт `int` заагдсан, `Math.multiplyExact` руу шилжвэл API-ийн зан төлөв өөрчлөгдөнө. Тусдаа өөрчлөлт гэж тэмдэглэсэн |
| `divideByZeroThrows` тест зөвхөн exception-ий төрлийг шалгадаг | Тестүүд | Зассан: мессежийг `assertEquals`-аар шалгадаг болгосон (шинэ commit) |
| `multiplyNegative`-д хоёулаа сөрөг тохиолдол (-2 * -3) дутуу | Зөв байдал / BVA | Зассан: `multiplyTwoNegatives` тест нэмсэн (шинэ commit) |

### AI-ийн олдворууд

Олдвор,Checklist-ийн чиглэл,Авторын хариу
"Calculator.java:22 — multiply(int a, int b) функцэд Integer.MAX_VALUE * 2 зэрэгт int overflow чимээгүй болох эрсдэлтэй; Math.multiplyExact ашиглах эсэх.",Зөв байдал,Няцаасан: даалгаварт int буцаах гарын үсэг заагдсан тул тусдаа өөрчлөлт гэж тэмдэглэсэн.
"Calculator.java:30 — divide(Integer.MIN_VALUE, -1) дуудалт дээр int overflow үүсэх тохиолдлыг зохицуулах эсвэл Javadoc-д тэмдэглэх эсэх.",Зөв байдал,"Хойшлуулсан/Няцаасан: одоогийн PR-ын хүрээнээс гадуур тул дараагийн асуудалд үлдээсэн (хэрэв засвар оруулсан бол ""Зассан"" гэж соль)."
"CalculatorTest.java:69-70 — divideByZeroThrows() тестэд IllegalArgumentException-ийн ""0-д хуваах боломжгүй"" мессежийг давхар шалгах санал.",Тестүүд,Хүлээн авч зассан: өөрийн review-тэй давхцсан тул мессежийг шалгадаг болгосон.
"CalculatorTest.java:51 — multiplyNegative() дээр хоёр сөрөг тооны үржвэр (-2, -3) болон multiply(0, 5) тэгш хэмийн тохиолдлыг нэмж тестлэх санал.",Тестүүд,Хүлээн авч зассан: multiplyTwoNegatives зэрэг дутуу тохиолдлыг нэмсэн.
Calculator.java:21-22 — multiply-ийн Javadoc дээр хязгаар эсвэл онцгой зан төлөвийг (overflow гэх мэт) товч тодруулах санал.,Уншигдах байдал,"Хүлээн авсан (эсвэл PR #1-ийн төгсгөлд Javadoc нэмээгүй бол ""Няцаасан: одоогийн тайлбар хангалттай"")."
"CalculatorTest.java:62-64 — divideTruncatesTowardZero, divideByZeroThrows-ийн @DisplayName-ийг илүү тодорхой бичих санал (divide(-7, 2) -> -3 г.м.).",Уншигдах байдал,Няцаасан: тестүүдийн нэр ба тайлбар уншигдахуйц тул өөрчлөөгүй.
Calculator.java:27-30 — b == 0 шалгалт болон мессеж нь дотоод бүтэц задруулаагүй сайн; харин int overflow-аас сэргийлэх шалгалт хэрэгтэй эсэхийг баталгаажуулах.,Аюулгүй байдал,Бүртгэсэн: b == 0 хэсэг батлагдсан; overflow шалгалтыг multiply/divide-ийн зөв байдлын мөртэй нэгтгэн авч үзсэн.
"Calculator.java:18-32 — multiply, divide методууд зөв газраа, public, нэг үүрэгтэй (Single Responsibility) нэмэгдсэн; асуудал илрээгүй.",Дизайн,Бүртгэсэн: нэмэлт засвар шаардлагагүй.
"PR ерөнхий (нийт ~45 мөр) — PR-ын хэмжээ жижиг сайн, гэхдээ тайлбар, commit мессежүүд, CI-ийн төлөв (ногоон эсэх) харагдахгүй байгаа тул LGTM-ийн өмнө шалгах.",Процесс,"Баталгаажуулсан: PR-ын тайлбарыг 3 хэсэгтэй бичиж, локал mvn verify болон CI-ийн төлөвийг шалгасны дараа нэгтгэсэн."

## Хэсэг 4. PR #2: улаан CI-ийг зориуд үзэх

PR #2: https://github.com/tuyaaak/lab15-sqat/pull/2

`percentOf`-ийг эхэнд зориуд муу бичсэн (буруу нэр `Percent_Of`, `{}`-гүй `if`, зайгүй оператор, тестгүй). Гурван commit-ийн түүх PR-ын Checks хэсэгт хадгалагдсан:

| Commit | Нөхцөл | CI | Локал нотолгоо |
| --- | --- | --- | --- |
| 1 | Муу код | Улаан: Checkstyle | `results/pr2-1-checkstyle.txt` |
| 2 | Хэв маяг зассан, тестгүй | Улаан: JaCoCo | `results/pr2-2-coverage.txt` |
| 3 | `percentOf`-д 2 тест нэмсэн | Ногоон | `results/pr2-3-green.txt` |

**Commit 1: Checkstyle.** Логийн гол мөрүүд:

```text
[ERROR] /home/tuyaaak/projects/lab15-review-ci/src/main/java/mn/edu/must/sqat/Calculator.java:34:19: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'. [MethodName]
[ERROR] /home/tuyaaak/projects/lab15-review-ci/src/main/java/mn/edu/must/sqat/Calculator.java:35:5: 'if' construct must use '{}'s. [NeedBraces]
[ERROR] /home/tuyaaak/projects/lab15-review-ci/src/main/java/mn/edu/must/sqat/Calculator.java:36:13: '*' is not followed by whitespace. [WhitespaceAround]
[ERROR] /home/tuyaaak/projects/lab15-review-ci/src/main/java/mn/edu/must/sqat/Calculator.java:36:13: '*' is not preceded with whitespace. [WhitespaceAround]
[ERROR] /home/tuyaaak/projects/lab15-review-ci/src/main/java/mn/edu/must/sqat/Calculator.java:36:19: '/' is not followed by whitespace. [WhitespaceAround]
[ERROR] /home/tuyaaak/projects/lab15-review-ci/src/main/java/mn/edu/must/sqat/Calculator.java:36:19: '/' is not preceded with whitespace. [WhitespaceAround]
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[34,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[35,5] (blocks) NeedBraces: 'if' construct must use '{}'s.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[36,13] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[36,13] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[36,19] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[36,19] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations. -> [Help 1]
```

**Commit 2: JaCoCo.** Хэв маягийг зассаны дараа гурав дахь хаалга унасан:

```text
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
```

**Commit 3: ногоон.** `percentOf`-д `percentOfBasic` ба `percentOfZeroDenominator` (b == 0 салаа) тест нэмэхэд бүх хаалга давж CI ногоон болсон.

### Яагаад эхний логт JaCoCo гарсангүй вэ

Maven-ий build lifecycle үе шатаар явдаг: `validate` → `compile` → `test` → ... → `verify`. Checkstyle-ийн `check` goal нь `validate` үе шатанд холбогдсон тул хамгийн түрүүнд ажиллаж, зөрчил байвал build тэнд зогсдог. Тест (`test` үе шат) болон JaCoCo-ийн хамралтын шалгалт (`verify` үе шат) хэзээ ч ажилладаггүй. Тиймээс эхний логт зөвхөн Checkstyle-ийн зөрчил байсан бөгөөд хэв маягийг зассаны дараа л JaCoCo-ийн хамралтын мөр гарсан.

## Дүгнэлт

Review нь CI-ийн барьж чадахгүй зүйлийг олсон: `multiply`-ийн int хэтрэлт, exception-ий мессеж шалгаагүй сул тест, хоёулаа сөрөг тохиолдлын дутагдал зэрэг нь Checkstyle, JaCoCo-д огт харагддаггүй утга, зорилгын асуудал. Харин CI хүн хийж чадахгүй зүйлийг найдвартай барьсан: нэг ажиллуулалтад 6 хэв маягийн зөрчлийг нэг ч алдалгүй тоолж, хамралтын харьцааг тоон хэлбэрээр шалгасан. Хүний нүд ийм жижиг зөрчлийг ядрах үедээ алддаг. Хамтрагчгүй тул ганцаараа review хийхэд 1 цагийн завсарлага авсны дараа ч өөрийн кодын сохор цэгийг олоход хүнд байсан бөгөөд AI-ийн review үүнийг нөхсөн ч түүний олдвор бүрийг шалгах шаардлагатай байв. Жижиг PR-ын зарчим батлагдсан: PR #1 цөөн мөртэй тул шалгахад хялбар, CI-ийн хариу хурдан ирсэн. Хаалгуудыг нэг нэгээр нь унагаж үзсэнээр улаан CI-ийн мессеж аль үе шатнаас ирснийг шууд ойлгодог болсон. Энэ процессыг курсын төслүүддээ хэрэглэхээр шийдсэн, учир нь main хамгаалагдсан байх нь буруу commit-ыг шууд оруулахаас сэргийлж, review-ийн дадлыг албадан бий болгодог.

## AI туслахын хэрэглээ

Review хэсэгт Gemini (Gemini 4 family)-ийг PR #1-ийн diff дээр review хийлгэж, олдвор бүрийг өөрөө шалгаж хүлээн авах/няцаах шийдвэр гаргасан (`review-ai.md`). `Calculator`, тестүүд, PR тайлбар, README-ийн эх бичвэрийг Claude (Claude Sonnet 5.5)-ийн тусламжтайгаар бэлдсэн бөгөөд бүх кодыг өөрөө ажиллуулж шалгасан, `results/` дахь гаралтууд миний бодит ажиллуулалтынх.
