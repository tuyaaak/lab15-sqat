# AI review: PR #1

- AI: Gemini
- Загвар: Gemini 4
- Огноо: 2026-12-20

## Prompt
```
Хавсаргасан файл нь Java төслийн Pull Request-ийн diff ба code review checklist юм.
Checklist-ийн 6 чиглэлээр (Зөв байдал, Тестүүд, Уншигдах байдал, Аюулгүй байдал,
Дизайн, Процесс) review хий. Олдвор бүрийг файл, мөр заасан тодорхой асуулт эсвэл
санал хэлбэрээр жагс. Олдвор тус бүрийн чиглэлийг нэрлэ. diff --git a/src/main/java/mn/edu/must/sqat/Calculator.java b/src/main/java/mn/edu/must/sqat/Calculator.java
index 34ff537..52ead78 100644
--- a/src/main/java/mn/edu/must/sqat/Calculator.java
+++ b/src/main/java/mn/edu/must/sqat/Calculator.java
@@ -18,8 +18,16 @@ public final class Calculator {
         return a - b;
     }
 
-    // TODO (PR #1): multiply(int a, int b) нэмэх
+    /** Хоёр тооны үржвэр. */
+    public int multiply(int a, int b) {
+        return a * b;
+    }
 
-    // TODO (PR #1): divide(int a, int b) нэмэх
-    //   - b == 0 үед IllegalArgumentException("0-д хуваах боломжгүй") шидэх
+    /** Хоёр тооны хуваалт. Үлдэгдэлтэй хуваалтыг тэг рүү тасалдаг (divide(-7, 2) == -3). */
+    public int divide(int a, int b) {
+        if (b == 0) {
+            throw new IllegalArgumentException("0-д хуваах боломжгүй");
+        }
+        return a / b;
+    }
 }
diff --git a/src/test/java/mn/edu/must/sqat/CalculatorTest.java b/src/test/java/mn/edu/must/sqat/CalculatorTest.java
index 85c9fc1..3fdea38 100644
--- a/src/test/java/mn/edu/must/sqat/CalculatorTest.java
+++ b/src/test/java/mn/edu/must/sqat/CalculatorTest.java
@@ -1,6 +1,7 @@
 package mn.edu.must.sqat;
 
 import static org.junit.jupiter.api.Assertions.assertEquals;
+import static org.junit.jupiter.api.Assertions.assertThrows;
 
 import org.junit.jupiter.api.DisplayName;
 import org.junit.jupiter.api.Test;
@@ -33,7 +34,39 @@ class CalculatorTest {
         assertEquals(-4, calc.subtract(3, 7));
     }
 
-    // TODO (PR #1): multiply, divide-ын тестүүд нэмэх
-    //   - divide(10, 2) == 5
-    //   - divide(x, 0) -> IllegalArgumentException (assertThrows)
+    @Test
+    @DisplayName("multiply: эерэг тоонууд")
+    void multiplyPositive() {
+        assertEquals(12, calc.multiply(3, 4));
+    }
+
+    @Test
+    @DisplayName("multiply: нэг нь 0")
+    void multiplyByZero() {
+        assertEquals(0, calc.multiply(5, 0));
+    }
+
+    @Test
+    @DisplayName("multiply: сөрөг тоо")
+    void multiplyNegative() {
+        assertEquals(-6, calc.multiply(-2, 3));
+    }
+
+    @Test
+    @DisplayName("divide: энгийн тохиолдол")
+    void divideBasic() {
+        assertEquals(5, calc.divide(10, 2));
+    }
+
+    @Test
+    @DisplayName("divide: үлдэгдэлтэй хуваалт тэг рүү тасалдана")
+    void divideTruncatesTowardZero() {
+        assertEquals(-3, calc.divide(-7, 2));
+    }
+
+    @Test
+    @DisplayName("divide: 0-д хуваахад exception")
+    void divideByZeroThrows() {
+        assertThrows(IllegalArgumentException.class, () -> calc.divide(10, 0));
+    }
 }
# Лаб 15 — Code review checklist (F.CSA313)

PR бүрийг доорх 6 чиглэлээр шалгаж, олдвор бүрээ PR-ын мөрөнд (inline) сэтгэгдэл болгон бичнэ.
"LGTM" гэж бичихийн өмнө бүх хэсгийг үнэхээр шалгасан байх ёстой!

## 1. Зөв байдал (Correctness)

- [ ] Код нь PR-ын тайлбарт бичсэн зорилгоо биелүүлж байна уу?
- [ ] Хязгаарын утгууд (0, сөрөг тоо, хамгийн их/бага) зөв ажиллах уу? (Лекц 8: BVA)
- [ ] Онцгой тохиолдол (хуваарь 0, null, хоосон утга) зохицуулагдсан уу?
- [ ] Off-by-one (>, >= андуурах) алдаа байна уу? (Лаб 9-ийн letterGrade-ийн алдааг сана!)

## 2. Тестүүд (Tests)

- [ ] Шинэ код бүр тесттэй ирсэн үү?
- [ ] Тестүүд утга шалгадаг уу, эсвэл зөвхөн "ажиллаж байна" гэж шалгадаг уу? (Лаб 11: сул тест)
- [ ] Алдааны замыг (exception) тестэлсэн үү?
- [ ] Тестийн нэр юуг шалгаж буйгаа хэлж чадаж байна уу?

## 3. Уншигдах байдал (Readability)

- [ ] Нэршил утгаа илэрхийлж байна уу? (x, temp, data биш)
- [ ] Функц нэг л зүйл хийж байна уу? Хэт урт функц байна уу?
- [ ] "Яагаад" гэдгийг тайлбарласан сэтгэгдэл хэрэгтэй газар байна уу?
- [ ] Давхардсан код байна уу?

## 4. Аюулгүй байдал (Security)

- [ ] Гаднаас ирсэн утгыг шалгалгүй ашигласан газар байна уу?
- [ ] Нууц үг, түлхүүр, токен код дотор хатуу бичигдсэн үү?
- [ ] Алдааны мэдээлэл дотоод бүтцийг задруулж байна уу?

## 5. Дизайн (Design)

- [ ] Энэ өөрчлөлт зөв газраа (зөв класс, зөв модуль) орсон уу?
- [ ] Шаардлагагүй нийтийн (public) гишүүн нэмэгдсэн үү?
- [ ] Ирээдүйд өргөтгөхөд саад болох шийдэл байна уу?

## 6. Процесс (Process)

- [ ] PR жижиг үү? (200 мөрөөс бага байвал сайн)
- [ ] PR-ын тайлбар "юу + яагаад + хэрхэн тестэлсэн" гурвыг агуулсан уу?
- [ ] Commit-ын мессежүүд утга илэрхийлж байна уу?
- [ ] CI ногоон уу? (Улаан CI-тай PR-ыг review хийхгүй!)

---

**Санамж:** Судалгаагаар review-ийн олдворын ~25% нь худал дохио байдаг.
Олдвор бүрээ "Энэ үнэхээр асуудал мөн үү?" гэж өөрөөсөө нэг удаа асууж байж бич.
Гэхдээ эргэлзсэн зүйлээ асуулт хэлбэрээр бичихэд буруудахгүй:
"Энд score = 60 үед юу болох вэ?" гэх мэт.
```

## AI-ийн хариулт (түүхий, засаагүй)

1. Зөв байдал (Correctness)
src/main/java/mn/edu/must/sqat/Calculator.java:22 — [Зөв байдал] multiply(int a, int b) функцэд Integer.MAX_VALUE болон 2 гэх мэт хязгаарын утгуудыг үржүүлэх үед int төрлийн халилт (integer overflow) чимээгүй болох эрсдэлтэй. Энд энгийн a * b ашиглах уу, эсвэл Math.multiplyExact(a, b) ашиглаж ArithmeticException шидүүлэх үү?

src/main/java/mn/edu/must/sqat/Calculator.java:30 — [Зөв байдал] divide(Integer.MIN_VALUE, -1) гэж дуудахад мөн int төрлийн халилт үүсч, хариу нь буцаад Integer.MIN_VALUE (-2147483648) болдог. Энэ хязгаарын тохиолдлыг зохицуулах шаардлагатай юу, эсвэл Javadoc дээрээ тэмдэглэж үлдээх үү?

2. Тестүүд (Tests)
src/test/java/mn/edu/must/sqat/CalculatorTest.java:69-70 — [Тестүүд] divideByZeroThrows() тестэд зөвхөн IllegalArgumentException.class шидэж байгааг шалгасан байна. Гэвч TODO дээр болон кодод тодорхой "0-д хуваах боломжгүй" гэсэн мессеж заасан тул IllegalArgumentException ex = assertThrows(...) ашиглан assertEquals("0-д хуваах боломжгүй", ex.getMessage()); гэж мессежийг нь давхар шалгаж болох уу?

src/test/java/mn/edu/must/sqat/CalculatorTest.java:51 — [Тестүүд] multiplyNegative() тест нь зөвхөн нэг сөрөг, нэг эерэг тоо (-2, 3) шалгажээ. Хоёр сөрөг тооны үржвэр эерэг гардаг (multiply(-2, -3) == 6) болон multiply(0, 5) зэрэг тэгш хэмийн тохиолдлыг нэмж тестлэх үү?

3. Уншигдах байдал (Readability)
src/main/java/mn/edu/must/sqat/Calculator.java:21-22 — [Уншигдах байдал] multiply функцийн Javadoc-ийг divide-ийнхтэй адил хязгаар эсвэл онцгой зан төлөвийн (overflow гэх мэт) талаар товч тодруулбал илүү ойлгомжтой болох болов уу?

src/test/java/mn/edu/must/sqat/CalculatorTest.java:62-64 — [Уншигдах байдал] divideTruncatesTowardZero болон divideByZeroThrows тестүүдийн @DisplayName нь ойлгомжтой байгаа ч бусад тестийн адил divide(-7, 2) -> -3 эсвэл "divide: 0-д хуваахад IllegalArgumentException" гэх мэтээр илүү тодорхой бичвэл тестийн тайлан уншихад амар байна уу?

4. Аюулгүй байдал (Security)
src/main/java/mn/edu/must/sqat/Calculator.java:27-30 — [Аюулгүй байдал] divide дотор b == 0 шалгалтыг хийж, дотоод бүтэц задруулаагүй, ойлгомжтой монгол мессеж ("0-д хуваах боломжгүй") буцаасан нь сайн байна. Харин гаднаас ирсэн int утгуудад overflow-аас сэргийлэх шалгалт хэрэгтэй эсэхийг баталгаажуулаарай (дээрх 1-р чиглэлтэй холбоотой). Нууц түлхүүр, токен хатуу бичигдсэн зүйл энэ diff-д алга.

5. Дизайн (Design)
src/main/java/mn/edu/must/sqat/Calculator.java:18-32 — [Дизайн] Шинэ multiply болон divide методууд нь Calculator класс дотроо зөв газраа, public хандалттайгаар нэмэгдсэн байна. Одоо байгаа add/subtract-тай ижил загвар, нэг л үүрэгтэй (Single Responsibility) хийгдсэн тул дизайны хувьд асуудал алга.

6. Процесс (Process)
PR ерөнхий (Diff нийт ~45 мөр) — [Процесс] PR-ийн хэмжээ маш жижиг (200 мөрөөс хол бага) бөгөөд нэг зорилготой (PR #1-ийн TODO-г хаах) байгаа нь маш сайн. Гэхдээ энэ хавсралтад PR-ын тайлбар ("юу + яагаад + хэрхэн тестэлсэн"), commit мессежүүд, болон CI-ийн төлөв (ногоон эсэх) харагдахгүй байгаа тул LGTM өгөхийн өмнө эдгээр гурвыг GitHub дээрээсээ заавал шалгана уу.