*Examples*

Simple BEL term:

    p(HGNC:AKT1)

>                TERM                        
>                +  +                        
>                |  |                        
>         .------+  +------.                 
>         |                |                 
>       fx(p)             ARG                
>                         + +                
>                         | |                
>                .--------+ +----------.     
>                |                     |     
>               NV                    ARG    
>               ++                    + +    
>               ||                    | |    
>         .-----++------.          .--+ +--. 
>         |             |          |       | 
>     pfx(HGNC)     val(AKT1)     NULL    NULL
