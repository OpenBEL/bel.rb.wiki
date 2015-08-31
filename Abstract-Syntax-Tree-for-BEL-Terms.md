### Description

A parser exists that will recognize different types of BEL expressions. The types that are currently recognized are:

- value (e.g. `AKT1`)
- namespaced value (e.g. `HGNC:AKT1`)
- term (e.g. `p(AKT1)`, `p(HGNC:AKT1)`, `tscript(p(HGNC:AKT1, pmod(S,Y,694))`)

### Examples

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
>                         .--++--.            .--+ +---------.
>                         |      |            |              |
>                     pfx(NULL)  P           NV             ARG
>                                            ++             + +
>                                            ||             | |
>                                         .--++--.       .--+ +-------.
>                                         |      |       |            |
>                                     pfx(NULL)  Y      NV           ARG
>                                                       ++           + +
>                                                       ||           | |
>                                                    .--++--.     .--+ +--.
>                                                    |      |     |       |
>                                                pfx(NULL) 694   NULL    NULL
>
>
>