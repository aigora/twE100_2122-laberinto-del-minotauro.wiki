## ¡¡Bienvenido a la wiki del laberinto del minotauro!!
![](https://github.com/aigora/twE100_2122-laberinto-del-minotauro/blob/master/logo.png)

En este programa, podrás divertirte a la vez que mejoras tus capacidades orientativas.

Además podrás disfrutarlo también con otra persona en el modo multijugador

## Ejecución del programa
La ejecución del programa es la siguiente:
  
 Para empezar, se pide al usuario su nombre, edad y un nombre de usuario. Este puede elegir si introducir datos genéricos o presentar sus propios datos. A continuación, decidirá si quiere guardar esos datos que ha introducido en el fichero de usuarios para que pueda usarlo en un futuro otra vez o no.

Si el usuario marca 1, aparece en pantalla el fichero con las opciones:
![image](https://user-images.githubusercontent.com/79969797/170764036-14933ae4-f569-4df2-8edb-d89e6afee64d.png)

Si se marca un numero que no tiene asignado un usuario, el programa te dirá que ese valor no es válido y te volverá a dar opción de elegir
![image](https://user-images.githubusercontent.com/79969797/170764241-426ecd0a-f88b-4394-a071-26327d13c252.png)

Sin embargo, si eliges una opción válida:
![image](https://user-images.githubusercontent.com/79969797/170764369-4872121d-ed38-4412-93c0-31f42a0c14e3.png)

Volviendo atrás, si el usuario decide pulsar 2 y utilizar sus propios datos, el programa le pedirá introducir dichos datos y posteriormente preguntará si los quiere guardar en el fichero que almacena los distintos usuarios.
![image](https://user-images.githubusercontent.com/79969797/170764752-33189573-7d79-49c0-94b0-bb9750da94f3.png)

Tanto si se decide guardar como no, lo siguiente que hace el programa es mostrarte el menú del juego para comenzar a jugar
![image](https://user-images.githubusercontent.com/79969797/170764959-09f088ae-6d9f-4da6-bedf-d189919bc1a6.png)

Si el usuario pulsa 1, se ejecuta el fichero que explica la dinámica del juego y vuelve a mostrar el menú.
![image](https://user-images.githubusercontent.com/79969797/170552957-03491561-fa78-41b5-988a-e8ca3f325fef.png)

Si el usuario pulsa 2, se inicia el juego multijugador; pidiendo al segundo jugador una decisión análoga a la que se le pidió al primero. El segundo usuario decidirá si escoger un usuario genérico que se encuentre en el fichero o compartir sus propios datos. Si anteriormente el jugador 1 guardó su perfil, el jugador 2 lo verá en la lista ya que ya estará guardado en el fichero.
![image](https://user-images.githubusercontent.com/79969797/170765655-bdea9545-60bf-4c2d-bd9c-31c7e6030fe1.png)
![image](https://user-images.githubusercontent.com/79969797/170765767-1bda90bd-fad5-4fe5-b6bd-a38ab341621f.png)

Si el jugador 2 decide introducir sus propios datos:
![image](https://user-images.githubusercontent.com/79969797/170766320-aae447b0-ab3d-478d-ac78-17aa7d9f2ec0.png)


Cuando se pulsa una tecla y enter, comienza el juego multijugador y aparece el laberinto en el que los dos usuarios podrán interactuar
![image](https://user-images.githubusercontent.com/79969797/170765980-7a82f909-3007-494a-ae0c-b795d6b4195b.png)

Cuando se termina el mapa multijugador, vuelve de nuevo al menú para que el usuario escoja otra opción o vuelva a repetir con la misma.
![image](https://user-images.githubusercontent.com/79969797/170555495-43a1b801-1721-439c-9796-a50d3ac9a570.png)

Si eliges la opción 3 en dicho menú, se inicia el modo individual, en el que primeramente te sale esto:
![image](https://user-images.githubusercontent.com/79969797/170556224-55eaa779-59a6-45c7-9236-cab47b59a03f.png)

Esto lo hemos utilizado para que no saliera directamente el laberinto borrando todo, sino que primero le introducimos en el juego y pausamos el programa con scanf hasta que el usuario decida comenzar. Cuando el usuario pulsa una letra y después enter, aparece el laberinto del cual tendrá que buscar la salida pudiendo verlo completamente.
![image](https://user-images.githubusercontent.com/79969797/170556694-fafc8529-b0f9-4345-90db-8a4c7f29ee1d.png)

Cuando encuentras la salida del primer laberinto, aparece el siguiente de más dificultad, del cual el usuario no puede ver su totalidad, sino que se tiene que ir moviendo y solo va a poder ver las coordenadas que están alrededor de su posición.
![image](https://user-images.githubusercontent.com/79969797/170557383-21515689-22e9-47ca-9a59-991978a7ae22.png)

Al terminar este laberinto, finaliza el modo individual y se le da otra vez la oportunidad al usuario de elegir opción en el menú del juego.
![image](https://user-images.githubusercontent.com/79969797/170558972-61e6f42c-ad2e-40f7-b6e2-db1718c3fafe.png)

Cuando el usuario pulsa 4, el programa lee el fichero que almacena diferentes nombres de juegos que están relacionados con laberintos y te vuelve a mostrar el menú.
![image](https://user-images.githubusercontent.com/79969797/170559359-33d9aaa9-1bc8-4112-acc0-1f97479188c1.png)

Por último; la última opción del menú, si el usuario pulsa el 5, el bucle se cierra y el programa termina.

![image](https://user-images.githubusercontent.com/79969797/170559622-be61cb7c-c2a4-4c64-9254-4490419ee03d.png)

Si para elegir opción en el menú el usuario introduce un número que no es ninguna de ellas, el programa imprimirá por pantalla que es una opción no válida y volverá a repetir el menú hasta que se introduzca un número válido.

![image](https://user-images.githubusercontent.com/79969797/170560257-87ab54a1-862f-4d2b-bac3-12fe4fb8fcf0.png)








 

  
  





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
Lo que hará esta función es cambiar el contenido del laberinto que está en la posición que le hemos pasado a la función, por el símbolo del jugador, es decir, lo cambia por la letra o.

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
Mediante esta función se imprimirá por pantalla únicamente la parte del laberinto más próxima al jugador, es decir, únicamente se verá por pantalla lo que rodea al jugador en cada momento.

Para usarla hay que pasarle el laberinto y sus dimensiones, tal y como hacíamos en la función _imprime_laberinto_, pero también será necesario pasarle la posición del jugador en cada momento. 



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
        
        jugador1(lab, pos_x_jug, pos_y_jug);
        //para ir actualizando el laberinto cada vez que se modifica la posicion del jugador
        //hasta que encuentre la salida

    }while(salida == 0);

}
```
Esta será la función principal del juego del laberinto en modo individual, tiene un contador _salida_ el cual se incrementa en caso de que el jugador encuentre la salida, y un bucle do-while, ya que queremos que se ejecute al menos una vez hasta que el jugador encuentre la salida. 

Cuando el jugador encuentra la salida, se incrementará la variable salida y con esto saldrá del bucle do-while, y terminará la ejecución de la función.

Esta función está compuesta a su vez de 3 funciones, que son _imprime_laberinto_, _entrada_ y _jugador1_.

La función _imprime_laberinto_, está explicada mas arriba en [funciones para imprimir laberintos](https://github.com/aigora/twE100_2122-laberinto-del-minotauro/wiki#--funciones-para-imprimir-laberintos).

Y la función _jugador1_ también está explicada arriba, en [utilizamos una función para cada jugador](https://github.com/aigora/twE100_2122-laberinto-del-minotauro/wiki#--utilizamos-una-funci%C3%B3n-para-cada-jugador).

Por tanto, explicaremos la función _entrada_:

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

Es básicamente la función que hace que se mueva el jugador por dentro del laberinto según desee el usuario, presionando distintas teclas para ir hacia arriba, hacia la derecha, hacia la izquierda o hacia abajo.

Para actualizar la posición del jugador en el laberinto, se proporciona la nueva posición a la función _jugador1_.

También cambia el contenido de la posición inicial del jugador, anterior al movimiento, por un espacio, para que no quede rastro del camino seguido por el jugador, sino solo la posición en que se encuentra el jugador en ese momento. 




### - **Funciones para el modo multijugador:**

```
void juego_multi(int laberinto1[Y][X], int pos_x_jug, int pos_y_jug, int pos_x_jug2, int pos_y_jug2){
    int salida = 0;
    int pillado = 0;

    do{ //este bucle se va a ejecutar durante todo el juego, y es do while porque queremos que se inicie al menos una vez y luego continue

        imprime_laberinto(laberinto1, Y, X); //para dibujar, imprimir, el laberinto en pantalla

        entrada_multi(laberinto1, &pos_x_jug, &pos_y_jug, &salida, &pos_x_jug2, &pos_y_jug2, &pillado);
        //para verificar y modificar las posiciones
        
        jugador1(laberinto1, pos_x_jug, pos_y_jug);
        jugador2(laberinto1, pos_x_jug2, pos_y_jug2);
        //para ir actualizando el laberinto cada vez que se modifica la posicion de los jugadores

    }while(salida == 0 && pillado == 0); //se ejecuta el bucle mientras salida valga 0 y pillado tambien
}
```
Esta función es semejante a la función _juego_ del modo individual, solo que ahora tendremos 2 contadores, el que teníamos para comprobar si el jugador ha encontrado la salida (_salida_), y otro contador para comprobar si el segundo jugador ha atrapado al primer jugador (_pillado_).

Al igual que la función _juego_, está compuesta de otras funciones, que son _imprime_laberinto_ , _entrada_multi_ y por último las funciones _jugador1_ y _jugador2_, ya que esta vez tendrá que modificar y por tanto ir actualizando las posiciones de 2 jugadores.

También se utiliza un bucle do-while dentro de la función, y saldrá del bucle bien cuando encuentre la salida y se incremente el contador _salida_, o bien cuando el segundo jugador atrape al primer jugador y se incremente el contador _pillado_.

Las funciones [jugador1, jugador 2](https://github.com/aigora/twE100_2122-laberinto-del-minotauro/wiki#--utilizamos-una-funci%C3%B3n-para-cada-jugador) e [imprime_laberinto](https://github.com/aigora/twE100_2122-laberinto-del-minotauro/wiki#--funciones-para-imprimir-laberintos) están explicadas arriba, por tanto explicaremos la función _entrada_multi_






```
void entrada_multi(int laberinto1[Y][X], int *pos_x_jug, int *pos_y_jug, int *salida, int *pos_x_jug2, int *pos_y_jug2, int *pillado){
    char tecla1; //para almacenar la orden de movimiento del usuario

    //para mover al jugador:
    if(laberinto1[*pos_y_jug][*pos_x_jug] != '*'  && laberinto1[*pos_y_jug2][*pos_x_jug2] != '*'){

        if(laberinto1[*pos_y_jug + 1][*pos_x_jug + 1] == '\0'){ //compruebo que no ha encontrado la salida
            *salida = 1;
        }

  
        else if(laberinto1[*pos_y_jug2][*pos_x_jug2] ==  laberinto1[*pos_y_jug][*pos_x_jug]){
                *pillado = 1;
            }


        else{ //si no ha encontrado la salida y el otro jugador no le ha pillado, pide orden de movimiento al jugador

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

                if(laberinto1[*pos_y_jug][*pos_x_jug] == 'M'){ //si en al moverse esta en la posicion del minotauro, pillado!!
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

                if(laberinto1[*pos_y_jug][*pos_x_jug] == 'M'){ //si en al moverse esta en la posicion del minotauro, pillado!!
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

                if(laberinto1[*pos_y_jug][*pos_x_jug] == 'M'){ //si en al moverse esta en la posicion del minotauro pillado!!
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

                if(laberinto1[*pos_y_jug][*pos_x_jug] == 'M'){ //si en al moverse esta en la posicion del minotauro, pillado!!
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
Esta función es semejante a la función _entrada_ para el modo de un solo jugador. Sin embargo, esta añade nuevas funcionalidades para que el segundo usuario pueda moverse a través del laberinto a la vez que lo hace el primer usuario (se añaden nuevas teclas que están asociadas al movimiento del jugador 2).


### - **Función para el laberinto con visión limitada:**

```
void juegosinvision(int lab[][X], int pos_x_jug, int pos_y_jug,jugador j[])
{
    int salida = 0;//para que cuando encuentre la salida se incremente y termine el juego

    do{ //este bucle se va a ejecutar durante todo el juego, y es do while porque queremos que se inicie al menos una vez y luego continue
        //dentro del bucle vamos a hacer 3 funciones:

        imprime_laberintosinvision(lab,Y,X,j,pos_x_jug,pos_y_jug);
         //para dibujar, imprimir, el laberinto en pantalla

        entrada(lab, &pos_x_jug, &pos_y_jug, &salida);
        //para verificar y modificar las posiciones
        //necesitaremos que lo que se modifique dentro de la funcion, se modifique tambien fuera
        //para modificar variables dentro y fuera de la funcion, haremos paso por referencia con punteros

        jugador1(lab, pos_x_jug, pos_y_jug);
        //para ir actualizando el laberinto cada vez que se modifica la posicion del jugador
        //hasta que encuentre la salida

    }while(salida == 0);
}

```
Esta función es análoga a la que se usa para el primer laberinto pero en vez de llamar a la función _imprime_laberinto_ llama a _imprime_laberintosinvision_, consiguiendo así que el laberinto se vaya actualizando viendo simplemente las coordenadas que se encuentran alrededor de la posición del jugador.

Las funciones que utiliza esta función son [jugador1](https://github.com/aigora/twE100_2122-laberinto-del-minotauro/wiki#--utilizamos-una-funci%C3%B3n-para-cada-jugador), [entrada](https://github.com/aigora/twE100_2122-laberinto-del-minotauro/wiki#--funci%C3%B3n-entrada) e [imprime_laberintosinvision](https://github.com/aigora/twE100_2122-laberinto-del-minotauro/wiki#--funciones-para-imprimir-laberintos)