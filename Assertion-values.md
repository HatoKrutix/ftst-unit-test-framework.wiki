## Macros signature
[A/E] = ASSERT or EXPECT
|  Macros  | Arguments | Optional types | Success when |
| :------: | :-------: | :------------: | :---------------: |
| EQ | expression, expected value | [A/E], type_specification | expression and expected value is equal |
| IS_TRUE | expression | [A/E], type_specification | expression is true |
| IS_FALSE | expression | [A/E], type_specification | expression is false |
## How to use
Функции можно использовать только в теле TEST()
```c
TEST(my_test)
{
    IS_TRUE(342);
    IS_FALSE(0);
    IS_FALSE(423, EXPECT);
    IS_TRUE(0);
    EQ(-1llu, 1, EXPECT, "llu");
    EQ(1, 3, ASSERT);
    EQ(2, 42);
}
```
## Different between ASSERT and EXPECT
Разница между ASSERT и EXPECT макросами заключается лишь в их поведении при ошибочном результате. EXPECT в случае ошибочного результата выводит сообщение об ошибке и продолжает выполнение теста, ASSERT же после вывода сообщения об ошибке завершает выполнение текущего теста 
|        | SUCCESS | FAILED |
| ------ | :-----: | :----: | 
| ASSERT | no effect | show error message and exit from test |
| EXPECT | no effect | show error message |

## Type specification
Для корректоного вывода в случае ошибки иногда требуется указывать тип сравниваемых значений, например при сравнении двух *long long*. По дефолту при выводе ошибки используется стандартный *int*. Синтаксис совпадает со стандартными спецификаторами printf
* Указывать необходимо параметр без ковычек (")
* **При указании некоректного типа данных поведение не определено**
```c
EQ(-1llu, 1llu, [A/E], "llu")
```