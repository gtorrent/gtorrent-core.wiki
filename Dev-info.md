* Coding style: Allman / ANSI (opening brace on own line)
* Indentation: tabs
* `all.h` is included in every file by a compiler argument
* There is no need to explicitly write `std::`, we have `using namespace std;` in `all.h`
* `all.h` has some common headers included, so don't included them manually