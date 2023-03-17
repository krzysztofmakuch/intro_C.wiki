# Po co te funkcje?
Osoby, które pracowały w Pythonie przywykły, że kod można zapisać kompletnie bez funkcji - jako skrypty. W C oczywiście nie ma takiej możliwości, o czym dowiedzieliście się na samym początku - w rozdziale poświęconym funkcji main. Funkcje w programowaniu służą do:
* 'automatyzacji' powtarzających się zadań
* organizacji kodu w czytelne bloki
* łatwego debugowania - czyli znajdywania błędów w mniejszych kawałkach kodu, którego zachowanie łatwo przewidzieć

### Automatyzacja
Praktycznym przykładem są funkcje wbudowane, np `printf` - wielokrotnie w tekście chcecie wypisać jakieś dane. 

### Organizacja kodu
Powiedzmy, że mamy taki pseudokod:

    function bubble_sort:
        while i_start < len(array)-1:
            i_loop = 0
            while i_loop < len(array)-1:
                if array[0] < array[1]
                    temporary = array[0]
                    array[0] = array[1]
                    array[1] = temporary
                i_loop = i_loop + 1
            i_start = i_start + 1

Powyższy pseudokod przedstawia (najbardziej) naiwne sortowanie bąbelkowe jakiejś tablicy do kolejności rosnącej. Występują w nim aż 3 piętra: while, while, if, co czyni kod trudnym do zrozumienia. W rzeczywistości sortowanie bąbelkowe jest bardzo proste i polega na:
1. weź pierwszy i drugi element, porównaj - jeżeli pierwszy jest większy to zamień kolejnością.
1. powtórz dla drugiego i trzeciego, trzeciego i czwartego itd.
1. zauważmy, że po taki jednym przebiegu na końcu znajduje się element największy (co w najbardziej naiwnym podejściu nie ma dużego znaczenia), ale nie mamy gwarancji co do elementów poprzedzających
1. powtórz powyższe len(array)-1 razy żeby zagwarantować, że podmiana może zajść dla wszystkich elementów.
Żeby poprawić czytelność kod możemy podzielić na etapy takie jak w w/w punktach:



