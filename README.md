#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

// ==========================================
// ESTRESTRUCTURAS DE DATOS (struct)
// ==========================================

// 1. Componente: Sesiones Activas (Lista Enlazada Simple)
typedef struct NodoSesion {
    int idSesion;
    char usuario[50];
    struct NodoSesion *siguiente;
} NodoSesion;

// 2. Componente: Turnos de Atención (Cola Dinámica)
typedef struct NodoTurno {
    int numeroTurno;
    char descripcion[100];
    struct NodoTurno *siguiente;
} NodoTurno;

typedef struct {
    NodoTurno *frente;
    NodoTurno *final;
} ColaTurnos;

// ==========================================
// PROTOTIPOS DE FUNCIONES
// ==========================================
void registrarBitacora(const char *modulo, const char *accion);
void mostrarBitacora();

void iniciarSesion(NodoSesion **cabeza);
void cerrarSesion(NodoSesion **cabeza);
void listarSesiones(NodoSesion *cabeza);
void liberarSesiones(NodoSesion **cabeza);

void encolarTurno(ColaTurnos *cola);
void atenderTurno(ColaTurnos *cola);
void listarTurnos(ColaTurnos *cola);
void liberarCola(ColaTurnos *cola);

void limpiarBuffer();

// ==========================================
// FUNCIÓN PRINCIPAL & MENÚS
// ==========================================
int main() {
    // Inicialización de las estructuras
    NodoSesion *listaSesiones = NULL;
    ColaTurnos colaTurnos = {NULL, NULL};
    
    int opcionPrincipal, opcionSub;

    registrarBitacora("Sistema", "Inicio del sistema de gestion integrado.");

    do {
        printf("\n========================================\n");
        printf("          MENU PRINCIPAL SISTEMA        \n");
        printf("========================================\n");
        printf("1. Gestion de Sesiones (Lista Enlazada)\n");
        printf("2. Gestion de Turnos (Cola Dinamica)\n");
        printf("3. Registro y Consulta de Bitacora (Archivo)\n");
        printf("4. Salir del Sistema\n");
        printf("Seleccione una opcion: ");
        
        if (scanf("%d", &opcionPrincipal) != 1) {
            printf("Por favor, introduce un numero valido.\n");
            limpiarBuffer();
            continue;
        }
        limpiarBuffer();

        switch (opcionPrincipal) {
            case 1: // Submenú de Sesiones
                do {
                    printf("\n--- GESTION DE SESIONES ---\n");
                    printf("1. Iniciar nueva sesion\n");
                    printf("2. Cerrar (eliminar) una sesion\n");
                    printf("3. Listar sesiones activas\n");
                    printf("4. Volver al menu principal\n");
                    printf("Seleccione una opcion: ");
                    if (scanf("%d", &opcionSub) != 1) { limpiarBuffer(); continue; }
                    limpiarBuffer();

                    if (opcionSub == 1) iniciarSesion(&listaSesiones);
                    else if (opcionSub == 2) cerrarSesion(&listaSesiones);
                    else if (opcionSub == 3) listarSesiones(listaSesiones);
                } while (opcionSub != 4);
                break;

            case 2: // Submenú de Turnos
                do {
                    printf("\n--- GESTION DE TURNOS ---\n");
                    printf("1. Generar nuevo turno (Encolar)\n");
                    printf("2. Atender siguiente turno (Desencolar)\n");
                    printf("3. Listar turnos en espera\n");
                    printf("4. Volver al menu principal\n");
                    printf("Seleccione una opcion: ");
                    if (scanf("%d", &opcionSub) != 1) { limpiarBuffer(); continue; }
                    limpiarBuffer();

                    if (opcionSub == 1) encolarTurno(&colaTurnos);
                    else if (opcionSub == 2) atenderTurno(&colaTurnos);
                    else if (opcionSub == 3) listarTurnos(&colaTurnos);
                } while (opcionSub != 4);
                break;

            case 3: // Submenú de Bitácora
                do {
                    printf("\n--- COMPONENTE BITACORA ---\n");
                    printf("1. Ver contenido de la bitacora (archivo.txt)\n");
                    printf("2. Añadir nota manual a la bitacora\n");
                    printf("3. Volver al menu principal\n");
                    printf("Seleccione una opcion: ");
                    if (scanf("%d", &opcionSub) != 1) { limpiarBuffer(); continue; }
                    limpiarBuffer();

                    if (opcionSub == 1) mostrarBitacora();
                    else if (opcionSub == 2) {
                        char nota[100];
                        printf("Ingrese la nota manual: ");
                        fgets(nota, sizeof(nota), stdin);
                        nota[strcspn(nota, "\n")] = 0; // Quitar salto de línea
                        registrarBitacora("Manual", nota);
                    }
                } while (opcionSub != 4);
                break;

            case 4:
                printf("Cerrando el sistema de forma segura...\n");
                registrarBitacora("Sistema", "Cierre definitivo del sistema.");
                // Liberar memoria dinámica antes de salir
                liberarSesiones(&listaSesiones);
                liberarCola(&colaTurnos);
                break;

            default:
                printf("Opcion invalida. Intente de nuevo.\n");
        }
    } while (opcionPrincipal != 4);

    return 0;
}

// ==========================================
// MODULO: BITÁCORA (Manejo de Archivos)
// ==========================================

// Escribe un registro con marca de tiempo en el archivo "bitacora.txt"
void registrarBitacora(const char *modulo, const char *accion) {
    FILE *archivo = fopen("bitacora.txt", "a"); // Modo "append" para no borrar lo anterior
    if (archivo == NULL) {
        printf("Error: No se pudo abrir o crear el archivo de bitacora.\n");
        return;
    }

    // Obtener la hora actual del sistema
    time_t t = time(NULL);
    struct tm tm = *localtime(&t);
    
    // Formato: [AAAA-MM-DD HH:MM:SS] [MODULO] Accion realizada.
    fprintf(archivo, "[%04d-%02d-%02d %02d:%02d:%02d] [%s] %s\n",
            tm.tm_year + 1900, tm.tm_mon + 1, tm.tm_mday,
            tm.tm_hour, tm.tm_min, tm.tm_sec, modulo, accion);

    fclose(archivo);
}

// Lee y muestra en pantalla todo el historial de la bitácora
void mostrarBitacora() {
    FILE *archivo = fopen("bitacora.txt", "r");
    if (archivo == NULL) {
        printf("\nLa bitacora esta vacia o aun no se ha creado ningun registro.\n");
        return;
    }

    char linea[200];
    printf("\n--- CONTENIDO DE BITACORA.TXT ---\n");
    while (fgets(linea, sizeof(linea), archivo) != NULL) {
        printf("%s", linea);
    }
    printf("---------------------------------\n");
    fclose(archivo);
}

// ==========================================
// MODULO: SESIONES (Lista Enlazada Simple)
// ==========================================

// Inserta un nuevo nodo al inicio de la lista enlazada (Uso de apuntador doble)
void iniciarSesion(NodoSesion **cabeza) {
    NodoSesion *nuevo = (NodoSesion *)malloc(sizeof(NodoSesion));
    if (nuevo == NULL) {
        printf("Error critico: Memoria insuficiente.\n");
        return;
    }

    printf("Ingrese ID de la sesion (entero): ");
    if (scanf("%d", &nuevo->idSesion) != 1) {
        printf("ID invalido. Operacion cancelada.\n");
        free(nuevo);
        limpiarBuffer();
        return;
    }
    limpiarBuffer();

    printf("Ingrese el nombre de usuario: ");
    fgets(nuevo->usuario, sizeof(nuevo->usuario), stdin);
    nuevo->usuario[strcspn(nuevo->usuario, "\n")] = 0; // Elimina el '\n'

    // Insertar al inicio
    nuevo->siguiente = *cabeza;
    *cabeza = nuevo;

    printf("Sesion iniciada con exito para: %s\n", nuevo->usuario);
    
    // Registrar evento en bitácora
    char bufferBitacora[100];
    sprintf(bufferBitacora, "Sesion Iniciada - ID: %d, Usuario: %s", nuevo->idSesion, nuevo->usuario);
    registrarBitacora("Sesiones", bufferBitacora);
}

// Elimina un nodo específico de la lista buscando por ID
void cerrarSesion(NodoSesion **cabeza) {
    if (*cabeza == NULL) {
        printf("No hay ninguna sesion activa en el sistema.\n");
        return;
    }

    int idBuscar;
    printf("Ingrese el ID de la sesion que desea cerrar: ");
    if (scanf("%d", &idBuscar) != 1) {
        printf("Entrada invalida.\n");
        limpiarBuffer();
        return;
    }
    limpiarBuffer();

    NodoSesion *temporal = *cabeza;
    NodoSesion *anterior = NULL;

    // Buscar el nodo a eliminar
    while (temporal != NULL && temporal->idSesion != idBuscar) {
        anterior = temporal;
        temporal = temporal->siguiente;
    }

    // Si no se encontró el elemento
    if (temporal == NULL) {
        printf("No se encontro ninguna sesion con el ID %d.\n", idBuscar);
        return;
    }

    // Si el nodo a eliminar es el primero (la cabeza)
    if (anterior == NULL) {
        *cabeza = temporal->siguiente;
    } else {
        anterior->siguiente = temporal->siguiente;
    }

    char bufferBitacora[100];
    sprintf(bufferBitacora, "Sesion Cerrada - ID: %d, Usuario: %s", temporal->idSesion, temporal->usuario);
    
    free(temporal); // Liberación de memoria dinámica
    printf("Sesion %d cerrada exitosamente.\n", idBuscar);
    
    registrarBitacora("Sesiones", bufferBitacora);
}

// Recorrido de la lista simple para imprimir los datos
void listarSesiones(NodoSesion *cabeza) {
    if (cabeza == NULL) {
        printf("\n[Lista Vacia] No hay sesiones activas.\n");
        return;
    }

    printf("\n--- LISTA DE SESIONES ACTIVAS ---\n");
    NodoSesion *actual = cabeza;
    while (actual != NULL) {
        printf("ID: %d | Usuario: %s\n", actual->idSesion, actual->usuario);
        actual = actual->siguiente;
    }
}

// Libera toda la memoria de la lista al cerrar el programa
void liberarSesiones(NodoSesion **cabeza) {
    NodoSesion *actual = *cabeza;
    NodoSesion *siguiente;
    while (actual != NULL) {
        siguiente = actual->siguiente;
        free(actual);
        actual = Electoral; // actual cambia al siguiente nodo almacenado
        actual = siguiente;
    }
    *cabeza = NULL;
}

// ==========================================
// MODULO: TURNOS (Cola Dinámica FIFO)
// ==========================================

// Añade un elemento al final de la cola
void encolarTurno(ColaTurnos *cola) {
    NodoTurno *nuevo = (NodoTurno *)malloc(sizeof(NodoTurno));
    if (nuevo == NULL) {
        printf("Memoria insuficiente.\n");
        return;
    }

    printf("Ingrese el numero de turno: ");
    if (scanf("%d", &nuevo->numeroTurno) != 1) {
        printf("Numero de turno invalido.\n");
        free(nuevo);
        limpiarBuffer();
        return;
    }
    limpiarBuffer();

    printf("Ingrese una breve descripcion del tramite: ");
    fgets(nuevo->descripcion, sizeof(nuevo->descripcion), stdin);
    nuevo->descripcion[strcspn(nuevo->descripcion, "\n")] = 0;

    nuevo->siguiente = NULL;

    // Si la cola está vacía, el nuevo nodo es tanto el frente como el final
    if (cola->final == NULL) {
        cola->frente = nuevo;
        cola->final = nuevo;
    } else {
        cola->final->siguiente = nuevo;
        cola->final = nuevo;
    }

    printf("Turno numero %d encolado correctamente.\n", nuevo->numeroTurno);

    char bufferBitacora[100];
    sprintf(bufferBitacora, "Turno Encolado - No: %d, Tramite: %s", nuevo->numeroTurno, nuevo->descripcion);
    registrarBitacora("Turnos", bufferBitacora);
}

// Remueve el primer elemento que entró a la cola (Frente)
void atenderTurno(ColaTurnos *cola) {
    if (cola->frente == NULL) {
        printf("\n[Cola Vacia] No hay turnos pendientes por atender.\n");
        return;
    }

    NodoTurno *temporal = cola->frente;
    printf("\n>>> Atendiendo Turno No: %d (%s) <<<\n", temporal->numeroTurno, temporal->descripcion);

    // Mover el frente al siguiente nodo
    cola->frente = cola->frente->siguiente;

    // Si al desencolar el frente queda vacío, el final también debe ser NULL
    if (cola->frente == NULL) {
        cola->final = NULL;
    }

    char bufferBitacora[100];
    sprintf(bufferBitacora, "Turno Atendido/Desencolado - No: %d", temporal->numeroTurno);
    
    free(temporal); // Liberamos memoria del nodo atendido
    registrarBitacora("Turnos", bufferBitacora);
}

// Muestra los turnos desde el frente hasta el final
void listarTurnos(ColaTurnos *cola) {
    if (cola->frente == NULL) {
        printf("\n[Cola Vacia] No hay turnos en espera.\n");
        return;
    }

    printf("\n--- COLA DE TURNOS EN ESPERA ---\n");
    NodoTurno *actual = cola->frente;
    int posicion = 1;
    while (actual != NULL) {
        printf("%d. Turno No: %d | Tramite: %s\n", posicion++, actual->numeroTurno, actual->descripcion);
        actual = actual->siguiente;
    }
}

// Libera toda la memoria de la cola
void liberarCola(ColaTurnos *cola) {
    NodoTurno *actual = cola->frente;
    NodoTurno *siguiente;
    while (actual != NULL) {
        siguiente = actual->siguiente;
        free(actual);
        actual = siguiente;
    }
    cola->frente = NULL;
    cola->final = NULL;
}

// ==========================================
// FUNCIONES DE UTILIDAD (Validaciones)
// ==========================================

// Limpia el residuo de caracteres en el buffer de entrada estándar (stdin)
void limpiarBuffer() {
    int c;

    
    while ((c = getchar()) != '\n' && c != EOF);
}
