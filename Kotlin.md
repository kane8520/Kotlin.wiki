Kotlin 정리

Kotlin Home Page : https://kotlinlang.org

fun sum(a: Int, b: Int): Int {
     return a + b
}
-----------> fun sum(a: Int, b: Int) = a + b

Java void -> Unit
val: Java final
var: Mutable 변수

var a =1
val s1 = "a is $a"

a = 2
val s2 = "${s1.replace("is", "was)}, but now is $a"

조건식
fun maxOf(a: Int, b: Int)= if(a > b) a else b

nullable
변수타입?

Java Object Type -> Any

자동 타입변환
fun getSringLength(obj: Any): Int? {
   if(obj is String) // obj 가 자동으로 String 타입으로 변환 도미
      return obj.length
   
   return null
}