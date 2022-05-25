## ¡¡Bienvenido a la wiki del laberinto del minotauro!!
![](https://github.com/aigora/twE100_2122-laberinto-del-minotauro/blob/master/logo.png)

En este programa, podrás divertirte a la vez que mejoras tus capacidades orientativas.

Además podrás disfrutarlo también con otra persona en el modo multijugador

## Ejecución del programa
La ejecución del programa es la siguiente:    

  
  





## Funciones del programa
Las funciones que hemos utilizado en el programa son las siguientes:


### - **Utilizamos una función para cada jugador:** 
```
void jugador1(int lab[][X], int pos_x_jug, int pos_y_jug){
    lab[pos_y_jug][pos_x_jug] = 'o';
}
```
Como se puede ver en el código anterior, el símbolo del jugador 1 será la letra o.
Esta función se utilizará tanto en el modo de juego individual como en el modo multijugador, y para usarla habrá que pasarle el nombre de la matriz que contiene el mapa del laberinto, y la posición del jugador.
Lo que hará esta función es cambiar el contenido del laberinto que está en la posición que le hemos pasado a la función por el símbolo del jugador, es decir, lo cambia por la letra o.

```
void jugador2(int laberinto1[Y][X],int pos_x_jug2, int pos_y_jug2){
    laberinto1[pos_y_jug2][pos_x_jug2] = 'M';
}
```
Como vemos en el fragmento de código anterior, el símbolo del jugador 2 será la letra M que hará referencia al minotauro.
El funcionamiento de esta función será exactamente igual a la función *jugador1*, solo que en este caso cambiará la posición del laberinto que le pasamos a la función por la letra M.

Esta función se utilizará únicamente en el modo multijugador, y no se utiliza la función _jugador1_ para asignarle un símbolo distinto al jugador 2, y poder diferenciar fácilmente cuál es cada jugador. 



### - **Funciones para imprimir laberintos:**

```
void imprime_laberinto(int lab[][X],int f,int c){
    system("cls"); //para que borre el mapa anterior de la pantalla e imprima el actualizado

    int i,j;

    printf("\nEstupendo, empecemos con el laberinto mas facil para entrar en calor. Tu objetivo...llegar a la meta lo antes posible\n\n");

    for(i=0; i<f; i++){
        for(j=0; j<c; j++){
            printf("%c ",lab[i][j]);
        }
        printf("\n");
    }

    printf("\n");

}
```
Esta primera función como su nombre indica imprimirá los laberintos por pantalla cada vez que realicemos un movimiento con el jugador, para saber que estamos haciendo en cada momento y por donde vamos.  

Para utilizar esta función, tendremos que pasarle el laberinto y sus dimensiones.  
  


```
void imprime_laberintosinvision(int lab[][58],int f,int c,jugador j[],int pos_x_jug,int pos_y_jug)
{
    system("cls");//para que borre el mapa anterior de la pantalla e imprima el actualizado
   printf("Bien jugado, para tener %i a%cos no esta mal :) Pasemos al siguiente laberinto, ahora con vision reducida...\n",j[0].edad,164);
    int i,l;

    for(i=pos_y_jug-2;i<=pos_y_jug+2; i++){
        for(l=pos_x_jug-2; l<=pos_x_jug+2; l++){
            printf("%c ",lab[i][l]);
        }
        printf("\n");
    }

    printf("\n");
}
```
Mediante esta función se imprimirá por pantalla únicamente la parte del laberinto más próxima al jugador, es decir, únicamente se  verá por pantalla lo que rodea al jugador en cada momento.

Al igual que la función _imprime_laberinto_, para usarla hay que pasarle el laberinto y sus dimensiones. 



### - **Funciones modo de juego individual:**

```
void juego(int lab[][X], int pos_x_jug, int pos_y_jug){
    int salida = 0;

    do{
        //dentro del bucle vamos a hacer 3 funciones:

        imprime_laberinto(lab,Y,X); //para dibujar, imprimir, el laberinto en pantalla

        entrada(lab, &pos_x_jug, &pos_y_jug, &salida);
        //para verificar y modificar las posiciones
        //necesitaremos que lo que se modifique dentro de la funcion, se modifique tambien fuera
        //para modificar variables dentro y fuera de la funcion, haremos paso por referencia con punteros

        actualiza(lab, pos_x_jug, pos_y_jug);
        //para ir actualizando el laberinto cada vez que se modifica la posicion del jugador
        //hasta que encuentre la salida

    }while(salida == 0);

}
```
Esta será la función principal del juego del laberinto en modo individual, tiene un contador _salida_ el cual se incrementa en caso de que el jugador encuentre la salida, y un bucle do-while, ya que queremos que se ejecute al menos una vez hasta que el jugador encuentre la salida. 

Cuando el jugador encuentra la salida, se incrementará la variable salida y con esto saldrá del bucle do-while, y terminará la ejecución de la función.

Esta función está compuesta a su vez de 3 funciones, que son _imprime_laberinto_, _entrada_ y _actualiza_.

La función _imprime_laberinto_, está explicada mas arriba en [funciones para imprimir laberintos](https://github.com/aigora/twE100_2122-laberinto-del-minotauro/wiki#--funciones-para-imprimir-laberintos).

Y la función _jugador1_ también está explicada arriba, en [utilizamos una función para cada jugador](https://github.com/aigora/twE100_2122-laberinto-del-minotauro/wiki#--utilizamos-una-funci%C3%B3n-para-cada-jugador).

Por tanto, explicaremos la función _entrada_.

### - Función _entrada_:
```
void entrada(int lab[][X], int *pos_x_jug, int *pos_y_jug, int *salida){
    char tecla; //para almacenar la orden de movimiento del usuario

    //tendremos que comprobar si ha encontrado la salida
    //tendremos que comprobar la posicion del jugador, para que no ocupe posiciones con pared o muro (*), y que lo introducido por teclado es correcto

    //para mover al jugador:
    if(lab[*pos_y_jug][*pos_x_jug] != '*'){

        if(lab[*pos_y_jug + 1][*pos_x_jug + 1] == '\0'){ //compruebo que no ha encontrado la salida
            //sumo 1 a la posicion de x y de y, para que al encontrar la salida termine, cuando este justo antes del caracter de finalizacion de cadena
            //si quito el +1, en la pos_y y en la pos_x, no termina al encontrar la salida
            *salida = 1;
        }

        else{ //si no ha encontrado la salida, pide orden de movimiento al jugador

            do{ //utilizo un do-while para asegurar que lo que ha introducido el usuario es correcto

                tecla = getch(); //utilizo funcion getch para introducir por teclado sin necesitar pulsar intro despues de introducir la letra

            }while(tecla != 'd' && tecla != 'a' && tecla != 'w' && tecla != 's');

            if(tecla == 'd'){ //movimiento a la derecha, para ello, sumo 1 a las columnas (pos_x_jug)

                if(lab[*pos_y_jug][*pos_x_jug] == 'o'){//para que no ponga el recorrido del jugador, solo la posicion actual
                    lab[*pos_y_jug][*pos_x_jug] = ' ';
                }

                *pos_x_jug = *pos_x_jug + 1;

                if(lab[*pos_y_jug][*pos_x_jug] == '*'){//si tiene muro esa posicion, lo devuelvo a la posicion original
                    *pos_x_jug = *pos_x_jug - 1; //lo muevo a la izquierda porque lo habia movido a la derecha
                }

            }

            if(tecla == 'a'){ //movimiento a la izquierda, para ello resto 1 a las columnas (pos_x_jug)

                if(lab[*pos_y_jug][*pos_x_jug] == 'o'){//para que no ponga el recorrido del jugador, solo la posicion actual
                    lab[*pos_y_jug][*pos_x_jug] = ' ';
                }

                *pos_x_jug = *pos_x_jug - 1;

                if(lab[*pos_y_jug][*pos_x_jug] == '*'){
                    *pos_x_jug = *pos_x_jug + 1;
                }

            }

            if(tecla == 'w'){ //movimiento hacia arriba, para ello resto 1 a las filas (pos_y_jug)

                if(lab[*pos_y_jug][*pos_x_jug] == 'o'){//para que no ponga el recorrido del jugador, solo la posicion actual
                    lab[*pos_y_jug][*pos_x_jug] = ' '; //cambia la posicion anterior del jugador si es un o por un espacio
                }

                *pos_y_jug = *pos_y_jug - 1;

                if(lab[*pos_y_jug][*pos_x_jug] == '*'){ //si tiene muro esa posicion, lo devuelvo a la posicion original
                    *pos_y_jug = *pos_y_jug + 1; //lo muevo hacia abajo porque lo habia movido hacia arriba
                }

            }

            if(tecla == 's'){ //movimiento hacia abajo, para ello sumo 1 a las filas (pos_y_jug)

                if(lab[*pos_y_jug][*pos_x_jug] == 'o'){//para que no ponga el recorrido del jugador, solo la posicion actual
                    lab[*pos_y_jug][*pos_x_jug] = ' ';
                }

                *pos_y_jug = *pos_y_jug + 1;

                if(lab[*pos_y_jug][*pos_x_jug] == '*'){ //si tiene muro esa posicion, lo devuelvo a la posicion original
                    *pos_y_jug = *pos_y_jug - 1; //lo muevo hacia arriba porque lo habia movido hacia abajo
                }

            }
        }
    }
}

```

### - Función _actualiza_:

```
void actualiza(int lab[][X], int pos_x_jug, int pos_y_jug){
    jugador1(lab, pos_x_jug, pos_y_jug); //hace llamada a la funcion jugador, para actualizar su posicion, es decir, la nueva posicion de 'o'
}
```

Esta función se encarga de actualizar la posición del jugador en el laberinto, es decir, proporciona la nueva posición a la función _jugador1_




### - **Funciones para el modo multijugador:**

```
void juego_multi(int laberinto1[Y][X], int pos_x_jug, int pos_y_jug, int pos_x_jug2, int pos_y_jug2){
    int salida = 0;
    int pillado = 0;

    do{ //este bucle se va a ejecutar durante todo el juego, y es do while porque queremos que se inicie al menos una vez y luego continue

        imprime_laberinto(laberinto1, Y, X); //para dibujar, imprimir, el laberinto en pantalla

        entrada_multi(laberinto1, &pos_x_jug, &pos_y_jug, &salida, &pos_x_jug2, &pos_y_jug2, &pillado);
        //para verificar y modificar las posiciones

        actualiza_multi(laberinto1, pos_x_jug, pos_y_jug, pos_x_jug2, pos_y_jug2);
        //para ir actualizando el laberinto cada vez que se modifica la posicion de los jugadores

    }while(salida == 0 && pillado == 0); //se ejecuta el bucle mientras la salida valga 0 y pillado tambien
}
```
Esta función es semejante a la función _juego_ del modo individual, solo que ahora tendremos 2 contadores, el que teníamos para comprobar si el jugador ha encontrado la salida (_salida_), y otro contador para comprobar si el segundo jugador ha atrapado al primer jugador (_pillado_).

Al igual que la función _juego_, está compuesta de 3 funciones, que son _imprime_laberinto_ , _entrada_multi_ y _actualiza_multi_.

También se utiliza un bucle do-while dentro de la función, y saldrá del bucle bien cuando encuentre la salida y se incremente el contador _salida_, o bien cuando el segundo jugador atrape al primer jugador y se incremente el contador _pillado_.






```
void entrada_multi(int laberinto1[Y][X], int *pos_x_jug, int *pos_y_jug, int *salida, int *pos_x_jug2, int *pos_y_jug2, int *pillado){
    char tecla1; //para almacenar la orden de movimiento del usuario

    //para mover al jugador:
    if(laberinto1[*pos_y_jug][*pos_x_jug] != '*'  && laberinto1[*pos_y_jug2][*pos_x_jug2] != '*'){

        if(laberinto1[*pos_y_jug + 1][*pos_x_jug + 1] == '\0'){ //compruebo que no ha encontrado la salida
            *salida = 1;
        }


        //condiciones para pillar??
        else if(laberinto1[*pos_y_jug2][*pos_x_jug2] ==  laberinto1[*pos_y_jug][*pos_x_jug]){ //si lo atraviesa no pilla
                *pillado = 1;
            }


        else{ //si no ha encontrado la salida, pide orden de movimiento al jugador

            do{ //utilizo un do-while para asegurar que lo que ha introducido el usuario es correcto

                tecla1 = getch();

            }while(tecla1 != 'd' && tecla1 != 'a' && tecla1 != 'w' && tecla1 != 's' && tecla1 != 'i' && tecla1 != 'l' && tecla1 != 'j' && tecla1 != 'k');

            if(tecla1 == 'd'){ //movimiento a la derecha, para ello, sumo 1 a las columnas (pos_x_jug)

                if(laberinto1[*pos_y_jug][*pos_x_jug] == 'o'){//para que no ponga el recorrido del jugador, solo la posicion actual
                    laberinto1[*pos_y_jug][*pos_x_jug] = ' ';
                }

                *pos_x_jug = *pos_x_jug + 1;

                if(laberinto1[*pos_y_jug][*pos_x_jug] == '*'){//si tiene muro esa posicion, lo devuelvo a la posicion original
                    *pos_x_jug = *pos_x_jug - 1; //lo muevo a la izquierda porque lo habia movido a la derecha
                }

                if(laberinto1[*pos_y_jug][*pos_x_jug] == 'M'){ //si en al moverse esta en la posicion del monstruo, pillado!!
                    *pillado = 1;
                }

            }

            if(tecla1 == 'a'){ //movimiento a la izquierda, para ello resto 1 a las columnas (pos_x_jug)

                if(laberinto1[*pos_y_jug][*pos_x_jug] == 'o'){//para que no ponga el recorrido del jugador, solo la posicion actual
                    laberinto1[*pos_y_jug][*pos_x_jug] = ' ';
                }

                *pos_x_jug = *pos_x_jug - 1;

                if(laberinto1[*pos_y_jug][*pos_x_jug] == '*'){
                    *pos_x_jug = *pos_x_jug + 1;
                }

                if(laberinto1[*pos_y_jug][*pos_x_jug] == 'M'){ //si en al moverse esta en la posicion del monstruo, pillado!!
                    *pillado = 1;
                }

            }

            if(tecla1 == 'w'){ //movimiento hacia arriba, para ello resto 1 a las filas (pos_y_jug)

                if(laberinto1[*pos_y_jug][*pos_x_jug] == 'o'){//para que no ponga el recorrido del jugador, solo la posicion actual
                    laberinto1[*pos_y_jug][*pos_x_jug] = ' '; //cambia la posicion anterior del jugador si es un o por un espacio
                }

                *pos_y_jug = *pos_y_jug - 1;

                if(laberinto1[*pos_y_jug][*pos_x_jug] == '*'){ //si tiene muro esa posicion, lo devuelvo a la posicion original
                    *pos_y_jug = *pos_y_jug + 1; //lo muevo hacia abajo porque lo habia movido hacia arriba
                }

                if(laberinto1[*pos_y_jug][*pos_x_jug] == 'M'){ //si en al moverse esta en la posicion del monstruo, pillado!!
                    *pillado = 1;
                }

            }

            if(tecla1 == 's'){ //movimiento hacia abajo, para ello sumo 1 a las filas (pos_y_jug)

                if(laberinto1[*pos_y_jug][*pos_x_jug] == 'o'){//para que no ponga el recorrido del jugador, solo la posicion actual
                    laberinto1[*pos_y_jug][*pos_x_jug] = ' ';
                }

                *pos_y_jug = *pos_y_jug + 1;

                if(laberinto1[*pos_y_jug][*pos_x_jug] == '*'){ //si tiene muro esa posicion, lo devuelvo a la posicion original
                    *pos_y_jug = *pos_y_jug - 1; //lo muevo hacia arriba porque lo habia movido hacia abajo
                }

                if(laberinto1[*pos_y_jug][*pos_x_jug] == 'M'){ //si en al moverse esta en la posicion del monstruo, pillado!!
                    *pillado = 1;
                }

            }


             if(tecla1 == 'l'){ //movimiento a la derecha, para ello, sumo 1 a las columnas (pos_x_jug)

                if(laberinto1[*pos_y_jug2][*pos_x_jug2] == 'M'){//para que no ponga el recorrido del jugador, solo la posicion actual
                    laberinto1[*pos_y_jug2][*pos_x_jug2] = ' ';
                }

                *pos_x_jug2 = *pos_x_jug2 + 1;

                if(laberinto1[*pos_y_jug2][*pos_x_jug2] == '*'){//si tiene muro esa posicion, lo devuelvo a la posicion original
                    *pos_x_jug2 = *pos_x_jug2 - 1; //lo muevo a la izquierda porque lo habia movido a la derecha
                }

            }

            if(tecla1 == 'j'){ //movimiento a la izquierda, para ello resto 1 a las columnas (pos_x_jug)

                if(laberinto1[*pos_y_jug2][*pos_x_jug2] == 'M'){//para que no ponga el recorrido del jugador, solo la posicion actual
                    laberinto1[*pos_y_jug2][*pos_x_jug2] = ' ';
                }

                *pos_x_jug2 = *pos_x_jug2 - 1;

                if(laberinto1[*pos_y_jug2][*pos_x_jug2] == '*'){
                    *pos_x_jug2 = *pos_x_jug2 + 1;
                }

            }

            if(tecla1 == 'i'){ //movimiento hacia arriba, para ello resto 1 a las filas (pos_y_jug)

                if(laberinto1[*pos_y_jug2][*pos_x_jug2] == 'M'){//para que no ponga el recorrido del jugador, solo la posicion actual
                    laberinto1[*pos_y_jug2][*pos_x_jug2] = ' '; //cambia la posicion anterior del jugador si es un o por un espacio
                }

                *pos_y_jug2 = *pos_y_jug2 - 1;

                if(laberinto1[*pos_y_jug2][*pos_x_jug2] == '*'){ //si tiene muro esa posicion, lo devuelvo a la posicion original
                    *pos_y_jug2 = *pos_y_jug2 + 1; //lo muevo hacia abajo porque lo habia movido hacia arriba
                }

            }

            if(tecla1 == 'k'){ //movimiento hacia abajo, para ello sumo 1 a las filas (pos_y_jug)

                if(laberinto1[*pos_y_jug2][*pos_x_jug2] == 'M'){//para que no ponga el recorrido del jugador, solo la posicion actual
                    laberinto1[*pos_y_jug2][*pos_x_jug2] = ' ';
                }

                *pos_y_jug2 = *pos_y_jug2 + 1;

                if(laberinto1[*pos_y_jug2][*pos_x_jug2] == '*'){ //si tiene muro esa posicion, lo devuelvo a la posicion original
                    *pos_y_jug2 = *pos_y_jug2 - 1; //lo muevo hacia arriba porque lo habia movido hacia abajo
                }

            }
    }
        }

}

```

```
void actualiza_multi(int laberinto1[Y][X], int pos_x_jug, int pos_y_jug, int pos_x_jug2, int pos_y_jug2){
    jugador1(laberinto1, pos_x_jug, pos_y_jug); //hace llamada a la funcion jugador, para actualizar su posicion, es decir, la nueva posicion de 'o'
    jugador2(laberinto1, pos_x_jug2, pos_y_jug2);
}
```

Esta función tal y como su nombre indica se utiliza para actualizar el laberinto, dando las nuevas posiciones a la función de cada jugador, en este caso, a diferencia de la función _actualiza_, hace llamadas a las funciones _jugador1_ y _jugador2_, ya que al tratarse del modo multijugador, tendrá que actualizar las posiciones de los 2 jugadores, pasando a sus respectivas funciones su posición y el mapa del laberinto.



### - **Función para el laberinto con visión limitada:**
```
void juegosinvision(int lab[][X], int pos_x_jug, int pos_y_jug,jugador j[])
{
    int salida = 0;//para que cuando encuentre la salida se incremente y termmine el juego

    do{ //este bucle se va a ejecutar durante todo el juego, y es do while porque queremos que se inicie al menos una vez y luego continue
        //dentro del bucle vamos a hacer 3 funciones:

        imprime_laberintosinvision(lab,Y,X,j,pos_x_jug,pos_y_jug);
         //para dibujar, imprimir, el laberinto en pantalla

        entrada(lab, &pos_x_jug, &pos_y_jug, &salida);

        //para verificar y modificar las posiciones
        //necesitaremos que lo que se modifique dentro de la funcion, se modifique tambien fuera
        //para modificar variables dentro y fuera de la funcion, haremos paso por referencia con punteros

        actualiza(lab, pos_x_jug, pos_y_jug);
        //para ir actualizando el laberinto cada vez que se modifica la posicion del jugador
        //hasta que encuentre la salida

    }while(salida == 0);
}

```