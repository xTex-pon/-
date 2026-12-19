package org.example

fun age(age: Int): Int{
    println("Сколько тебе лет?")
    val age = readln().toInt()
    println("Тебе: ${age + 10} лет")
    return age
}

fun main() {
    age(10)
}
