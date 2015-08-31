*Examples*

Simple protein term:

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


Modified protein term:

    p(SFAM:"STAT5 Family",pmod(P,Y,694))

>                TERM                        
>                +  +                        
>                |  |                        
>         .------+  +------.                 
>         |                |                 
>       fx(p)             ARG                
>                         + +                
>                         | |                
>                .--------+ +----------------.     
>                |                           |     
>               NV                          ARG    
>               ++                          + +    
>               ||                          | |    
>         .-----++------.                .--+ +-----------. 
>         |             |                |                | 
>     pfx(SFAM)     val(STAT5 Family)   TERM             ARG
>                                       +  +             + +
>                                       |  |             | |
>                                    .--+  +--.       .--+ +--.
>                                    |        |       |       |
>                                  fx(pmod)  ARG     NULL    NULL
>                                            + +
>                                            | |
>                             .--------------+ +--.
>                             |                   |
>                            NV                  ARG
>                            ++                  + +
>                            ||                  | |
>                         .--++--.            .--+ +---------------.
>                         |      |            |                    |
>                     pfx(NULL)  P           NV                   ARG
>                                            ++                   + +
>                                            ||                   | |
>                                         .--++--.             .--+ +----------.
>                                         |      |             |               |
>                                     pfx(NULL)  Y            NV              ARG
>                                                             ++              + +
>                                                             ||              | |
>                                                          .--++--.        .--+ +--.
>                                                          |      |        |       |
>                                                      pfx(NULL) 694      NULL    NULL
>
>
>