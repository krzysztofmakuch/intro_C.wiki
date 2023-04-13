Powiedzmy, że chcecie policzyć sumę kolejnych liczb.
1 + 2 + 3 + 4 + .... + n
Jak możemy rozwiązać taki problem...

1. Rozwiązanie iteracyjne

Czyli jedziemy w pętli na piechotę:

    while i <= n: 
    {
        k = k + i;
        ++i;
    }

1. Rozwiązanie rekurencyjne
Na początek zauważmy, że dodawanie liczb można zapisać tak:

> k0 = 1 <br/>
> kn = kn-1 + kn   gdy    n>0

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