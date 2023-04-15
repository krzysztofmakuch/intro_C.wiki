Dotychczas zajmowaliśmy się tablicami statycznymi o z góry zadanej wielkości `int A[4] = {1,2,3,4}`. Teraz wprowadzimy dwa dodatkowe sposoby tworzenia tablic:
1. VLA - variable length array
1. Tablice z dynamicznie alokowaną pamięcią

### VLA
Możliwe, że niektórzy z Was nieswiadomie użyli już tablic w ten sposób. VLA to nic innego jak tablica zainicjalizowana w ten sposób:

    int len = 5;
    char arr[len] = {};

W zasadzie VLA nie różni się od tablicy statycznej. Długość podana jest zmienną, ale nadal - sama tablica ma zadaną wielkość. Ten typ tablic został wprowadzony w standardzie... nie pamiętam którym, ale w starszych kompilatorach go nie ma.

### Tablice dynamicznie alokowane
To jest sposób tworzenia tablic, który tak na prawdę nas interesuje.