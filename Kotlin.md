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

val items = listOf("apple", "banana", "kiwi") // 리스트 생성

when expression (java switch case)
fun describe(obj: Anh): String =
   when(obj) {
     1 -> "One"
     "Hello" -> "Greeting"
     is Long -> "Long"
     !is String -> "Not a string"
     else -> "Unknown"
}

ranges
val x = 3
if(x in 1..10) {
1~10 사이인지
}


collections
val items = listOf("apple", "banana", "kiwi")
for(item in items) {
}

val items = setOf("apple", "banana", "kiwi")
when {
   "orange" in items -> println("juicy")
   "apple" in items -> println("apple is fine too")
}

val fruits = listOf("banana", "avocado", "apple", "kiwi")
fruits.filter{it.startWith("a")}.sortedBy{it}.map{it.toUpperCase()}.forEach{println(it)}