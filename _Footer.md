| Go                         | libgo(C++)                  |
| -----                      |----                         |
| go foo()                   | go foo;                     |
| go foo(arg1, arg2)         | go []{ foo(arg1, arg2); }   |
| runtime.Gosched()          | co_yield;                   |
| c := make(chan bool)       | co_chan<bool> c;            |
| c <- x                     | c << x;                     |
| x := <- c                  | c >> x;                     |
