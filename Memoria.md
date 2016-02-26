#Descripción de la organización del código en ficheros y funciones

##Ordenados por orden de ejecución
 

**1-Fichero Modografico (modogr.asm) carga el modo grafico de la pantalla virtual en 320X200

**2-Funcion Guardar, guarda en una variable auxiliar la dirección de la rutina de tratamiento de interrupción actual

**3-Funcion Pintar_tablero, que a su vez llama al fichero dibujaFotograma (dfoto.asm)

**4-Fichero Refrescar (refresca.asm)

**5-Funcion terminar, la encargada de finalizar la ejecucion del programa

**6-Estados:
	-La X representa cualquier otra tecla o en caso de ser ESC iria al “estado” finaliza



**0	Estado CERO esquina superior izquierda cero:

    CMP array_teclas[dch],1
	    JnZ derecha_no
            mov array_teclas[dch],0
            call derecha0
	    jmp bucle
    derecha_no:	
    CMP array_teclas[abj],1
	    JnZ abajo_no
	    mov array_teclas[abj],0
	    call abajo0
	    jmp bucle
    abajo_no:
    CMP array_teclas[escape], 1
    JZ  mini_finalizar0
    MOv array_teclas[izq],0 ;limpiamos las teclas q sobran
    MOv array_teclas[arr],0 ;limpiamos las teclas q sobran
    JMP cero  




**1	Estado UNO esquina superior derecha uno:

    CMP array_teclas[izq],1
	    JnZ izquierda_no
   	    mov array_teclas[izq],0
	    call izquierda1
	    jmp bucle
    izquierda_no:
    CMP array_teclas[abj],1
        JnZ abajo_no1
	    mov array_teclas[abj],0
	    call abajo1
	    jmp bucle
    abajo_no1:
    CMP array_teclas[escape], 1
       JZ  mini_finalizar
    MOv array_teclas[dch],0 ;limpiamos las teclas q sobran
    MOv array_teclas[arr],0 ;limpiamos las teclas q sobran
    JMP uno

**2	Estado DOS esquina inferior izquierda dos:

    CMP array_teclas[arr],1
	    JnZ arriba2_no
 	    mov array_teclas[arr],0
	    call arriba2
	    jmp bucle
    arriba2_no:
    CMP array_teclas[dch],1
	    JnZ derecha2_no
	    mov array_teclas[dch],0
	    call derecha2
	    jmp bucle
    derecha2_no:
    cMP array_teclas[escape],1
	    JZ mini_finalizar
    MOv array_teclas[abj],0 ;limpiamos las teclas q sobran
    MOv array_teclas[izq],0 ;limpiamos las teclas q sobran
    JMP dos

3	Estado TRES esquina inferior derecha
tres:

    CMP array_teclas[izq],1
	    JnZ izquierda3_no
	    mov array_teclas[izq],0
	    call izquierda3
	    jmp bucle
    izquierda3_no:
    CMP array_teclas[arr],1
	    JnZ arriba3_no
	    mov array_teclas[arr],0
	    call arriba3
	    jmp bucle
    arriba3_no:
    CMP array_teclas[escape],1
	    JZ mini_finalizar
    MOv array_teclas[dch],0 ;limpiamos las teclas q sobran
    MOv array_teclas[abj],0 ;limpiamos las teclas q sobran
    JMP tres

4	Estado CUATRO pasillo superior
cuatro:

    CMP array_teclas[dch],1
	    JnZ derecha4_no
	    mov array_teclas[dch],0
	    call derecha4
	    jmp bucle
    derecha4_no:
    CMP array_teclas[izq],1
	    JnZ izquierda4_no
   	    mov array_teclas[izq],0
	    call izquierda4
	    jmp bucle
    izquierda4_no:
    CMP array_teclas[abj],1
	    JnZ abajo4_no
	    mov array_teclas[abj],0
	    call abajo4
	    jmp bucle
    abajo4_no:
    CMP array_teclas[escape], 1
       JZ  medio_finalizar
    MOv array_teclas[arr],0 ;limpiamos las teclas q sobran
    JMP cuatro

5	Estado CINCO pasillo derecho
cinco:

    CMP array_teclas[abj],1
	    JZ abajo5
    CMP array_teclas[arr],1
	    JZ arriba5
    CMP array_teclas[izq],1
	    JnZ izquierda5_no
   	    mov array_teclas[izq],0
	call izquierda5
	jmp bucle
    izquierda5_no:
    CMP array_teclas[escape], 1
       JZ  medio_finalizar
     MOv array_teclas[dch],0 ;limpiamos las teclas q sobran
    JMP cinco



6	Estado SEIS pasillo inferior
seis:

    CMP array_teclas[dch],1
	    JnZ derecha6_no
   	    mov array_teclas[dch],0
	    call derecha6
	    jmp bucle
    derecha6_no:
    CMP array_teclas[izq],1
	    JnZ izquierda6_no
	    mov array_teclas[izq],0
	    call izquierda6
	    jmp bucle
    izquierda6_no:
    CMP array_teclas[arr],1
	    JnZ arriba6_no
	    mov array_teclas[arr],0
	    call arriba6
	    jmp bucle
    arriba6_no:
    CMP array_teclas[escape],1
	    JZ super_finalizar
    MOv array_teclas[abj],0 ;limpiamos las teclas q sobran
    JMP seis

7	Estado SIETE pasillo izquierda	
siete:

CMP array_teclas[abj],1
	JnZ abajo7_no
	mov array_teclas[abj],0
	call abajo7
	jmp bucle
abajo7_no:
CMP array_teclas[arr],1
	JnZ arriba7_no
	mov array_teclas[arr],0
	call arriba7
	jmp bucle
arriba7_no:
CMP array_teclas[dch],1
	JnZ derecha7_no
	mov array_teclas[dch],0
	call derecha7
	jmp bucle
derecha7_no:
CMP array_teclas[escape], 1
   JZ  super_finalizar
MOv array_teclas[izq],0 ;limpiamos las teclas q sobran
JMP siete



8	estado OCHO centro
ocho:
CMP array_teclas[escape], 1
  JZ  finalizar
CMP array_teclas[abj],1
	JnZ abajo8_no
	mov array_teclas[abj],0
	call abajo8
	jmp bucle
abajo8_no:
CMP array_teclas[arr],1
	JnZ arriba8_no
	mov array_teclas[arr],0
	call arriba8
	jmp bucle
arriba8_no:
CMP array_teclas[izq],1
	JnZ izquierda8_no
	mov array_teclas[izq],0
	call izquierda8
	jmp bucle
izquierda8_no:
CMP array_teclas[dch],1
	JnZ derecha8_no
	mov array_teclas[dch],0
	call derecha8
	jmp bucle
derecha8_no:
JMP ocho

7- Funcion restaurar, restauramos la rutina original del teclado
8- Fichero modografico (modogr.asm) pero esta vez para volver al modo texto
