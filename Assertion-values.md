## Macros signature
[A/E] = ASSERT or EXPECT
|  Macros  | Arguments | Optional types | Success when |
| :------: | :-------: | :------------: | :---------------: |
| [A/E]_EQ | expression, expected value | type specification | expression and expected value is equal |
| [A/E]_TRUE | expression | | expression is true |
| [A/E]_FALSE | expression | | expression is false |
## How to use
Функции можно использовать только в теле TEST()
```c
TEST(my_test)
{
    EXPECT_TRUE(342);
    EXPECT_FALSE(0);
    EXPECT_FALSE(423);
    ASSERT_TRUE(0);
    EXPECT_EQ(-1llu, 1, llu,);
    EXPECT_EQ(1, 3);
    ASSERT_EQ(2, 42);
}
```
## Different between ASSERT and EXPECT
Разница между ASSERT и EXPECT макросами заключается лишь в их поведении при ошибочном результате. EXPECT в случае ошибочного результата выводит сообщение об ошибке и продолжает выполнение теста, ASSERT же после вывода сообщения об ошибке завершает выполнение текущего теста 
|        | SUCCESS | FAILED |
| ------ | :-----: | :----: | 
| ASSERT | no effect | show error message and exit from test |
| EXPECT | no effect | show error message |

## Type specification (_EQ)
Для корректоного вывода в случае ошибки иногда требуется указывать тип сравниваемых значений, например при сравнении двух *long long*. По дефолту при выводе ошибки используется стандартный *int*. Синтаксис совпадает со стандартными спецификаторами printf
* Указывать необходимо параметр без ковычек (")
* **При указании некоректного типа данных поведение не определено**
* **После указания типа обязательно нужно добавить ',' как в примере ниже:** ~~надеюсь это временный костыль, от которого я в ближайшее время избавлюсь~~
```c
EXPECT_EQ(-1llu, 1llu, llu,)
```