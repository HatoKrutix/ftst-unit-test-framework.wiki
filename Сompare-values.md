## Сompare functions signature
|  Macros  | Arguments | Optional params | Success when |
| :------: | :-------: | :------------: | :---------------: |
| EQ | **expression, expected value** | **type_specification, [A/E]\*, description format string, args\*\*** | values is equal |
| NE | *same as above* | *same as above* | values is not equal |
| LESS | *same as above* | *same as above* | expression less then expected |
| LESSEQ | *same as above* | *same as above* | expression less or equal then expected |
| MORE | *same as above* | *same as above* | expression more then expected |
| MOREEQ | *same as above* | *same as above* | expression more or equal then expected |
| STR_EQ | **first string, second string** | **[A/E]\*, description format string, args\*\*** | strings are the same |
| STR_\*\*\* | *same as above* | *save as above* | \*\*\* |
| IS_TRUE | **expression** | **type_specification, [A/E], description format string, args\*\*** | expression is true |
| IS_FALSE | *same as above* | *same as above* | expression is false |

\* - [A/E] = ASSERT or EXPECT or any function executed after expression failed

\*\* - any number of args for description format string. args should be enclosed in a function ARGS() or FTST_ARGS()

\*\*\* - any of NE, LESS, LESSEQ, etc with expected behaviour
## How to use
Функции можно использовать только в теле TEST() или в функциях вызываемых из тела функции TEST(). В остальных случаях поведение не определено
```c
TEST(my_test)
{
    IS_TRUE(342);
    IS_FALSE(0);
    IS_FALSE(423, i, EXPECT);
    IS_TRUE(0);
    EQ(-1llu, 1, llu);
    EQ(1, 3, i, ASSERT);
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
EQ(-1llu, 1llu, llu);
```