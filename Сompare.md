## Сompare functions signature
|  Macros  | Arguments | Optional types | Success when |
| :------: | :-------: | :------------: | :---------------: |
| EQ | **expression, expected value** | **[A/E]\*, type_specification** | values is equal |
| NE | *same as above* | *same as above* | values is not equal |
| LESS | *same as above* | *same as above* | expression value less then expected value |
| LESSEQ | *same as above* | *same as above* | expression value less or equal then expected value |
| MORE | *same as above* | *same as above* | expression value more then expected value |
| MOREEQ | *same as above* | *same as above* | expression value more or equal then expected value |
| STR_EQ | **first string, second string** | **[A/E]\*** | strings are the same |
| STR_[]\*\* | *same as above* | *save as above* | \*\* |
| IS_TRUE | **expression** | **[A/E], type_specification** | expression is true |
| IS_FALSE | *same as above* | *same as above* | expression is false |

\* - [A/E] = ASSERT or EXPECT

\*\* - any of NE, LESS, LESSEQ, etc with expected behaviour
## How to use
Функции можно использовать только в теле TEST() или в функциях вызываемых из тела функции TEST(). В остальных случаях поведение не определено
```c
TEST(my_test)
{
    IS_TRUE(342);
    IS_FALSE(0);
    IS_FALSE(423, EXPECT);
    more_asserts(5, 10); // Hide one more expression compare
    IS_TRUE(0);
    EQ(-1llu, 1, EXPECT, llu);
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
```c
EQ(-1llu, 1llu, [A/E], llu);
```