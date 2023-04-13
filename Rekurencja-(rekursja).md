Powiedzmy, że chcecie policzyć sumę kolejnych liczb.
1 + 2 + 3 + 4 + .... + n<sub>max</sub>
Jak możemy rozwiązać taki problem...

1. Rozwiązanie iteracyjne

Czyli jedziemy w pętli na piechotę:

    while i <= n: 
    {
        k = k + i;
        ++i;
    }

1. Rozwiązanie rekurencyjne
Na początek zauważmy, że dodawanie kolejnych liczb dodatnich można zapisać tak:

k<sub>n</sub> = k<sub>n-1</sub> + k<sub>n</sub>   dla    <sub>max</sub>>n>0

Taki zapis to nic innego jak rekurencja - odwołanie wzoru do samego siebie. W C trzeba napisać funkcję, która odwołuje się do samej siebie.

    #include  <stdio.h>
    
    int sum_no(int x)
    {
        if (x > 0){
        x = x + sum_no(x-1);
        }
        return x;
    }
        
    int main(void)
    {
        int p;
        p = sum_no(0);
        printf("%d\n", p);
    }

W zależności od problemu łatwiej może być wymyślić rozwiązanie rekurencyjne bądź iteracyjne (Oczywiście w problemie powyżej najłatwiej użyć gotowego wzoru, ale nie zawsze macie taką możliwość). Zaletą rekursji jest właśnie ta łatwość rozwiązania **wybranych **problemów. 'Szkolnymi' problemami rozwiązywanymi rekurencyjnie jest silnia i ciąg fibonacciego. Bardziej zaawansowanym problemem są wieże hanoi (https://pl.wikipedia.org/wiki/Wie%C5%BCe_Hanoi). 

Teraz wada - spójrzcie na kod powyżej przestawiający dodawanie. W rozwiązaniu iteracyjnym w każdym kroku zmienna k<sub>n</sub> podstawiona jest przez kolejną wartość k<sub>n</sub> + n, czyli cały czas zajęta jest taka sama ilość pamięci. Natomiast w rozwiązaniu rekurencyjnym zapisany zostaje cały ciąg wyników pośrednich.

Ponadto zwykle wykonanie funkcji rekursyjnej jest wolniejsze niż w wypadku rozwiązania iteracyjnego.
