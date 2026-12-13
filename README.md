# 1-DAW

## 1. Fundamentos del sistema
Software de gestión de bancos, para gestionar a los clientes y sus productos: altas de clientes, cuentas, tarjetas, préstamos, transferencias, incidencias e informes.

Tipo de tarea: 
Es software de aplicación y automatiza el trabajo de los empleados del banco. 

Método de distribución:
 Es un software como servicio en la nube, se encarga del alojamiento, las actualizaciones, los parches de seguridad y las copias de seguridad. 

Licencia de software:
 Es un software propietario el código le pertenece a la empresa y el banco no puede verlo, el cliente paga una suscripción anual según el número de usuarios e incluye soporte, mantenimiento y actualizaciones.

Técnicas para recabar requisitos:
La principal técnica sería entrevistas con directores de oficina, cajeros y gestores.
Observación directa: seguir una jornada de trabajo en una oficina.
Análisis de documentos y normativa: RGPD, Banco de España, prevención de blanqueo de capitales.

2. Análisis y especificación de requisitos
Técnicas para recabar requisitos
Entrevistas (técnica principal) con directores de oficina, cajeros y gestores.
Observación directa: seguimiento de una jornada de trabajo en una oficina.
Análisis de documentos y normativa: RGPD, Banco de España y prevención de blanqueo de capitales.

Requisitos funcionales
RF1	Alta, modificación y baja de clientes con sus datos personales y documentación.
RF2	Gestión de cuentas bancarias.
RF3	Gestión de tarjetas.
RF4	Gestión de préstamos.
RF5	Realización y registro de transferencias, ingresos y reintegros.
RF6	Registro y seguimiento de incidencias y reclamaciones de clientes.
RF7	Gestión de usuarios internos con roles y permisos.
RF8	Generación de informes y alertas exportables a PDF y Excel.

Requisitos no funcionales
RNF1	Seguridad	Autenticación de doble factor y cifrado de datos en tránsito y en reposo.
RNF2	Trazabilidad	Registro de auditoría de todas las acciones sobre datos de clientes.
RNF3	Legalidad	Cumplimiento del RGPD y de la normativa del Banco de España.
RNF4	Rendimiento	Respuesta en menos de 2 segundos con 500 usuarios simultáneos.
RNF5	Disponibilidad	99,9 % anual, con copias de seguridad diarias.
RNF6	Usabilidad	Interfaz intuitiva, con aprendizaje en pocas horas de formación.
RNF7	Escalabilidad y mantenibilidad	Arquitectura modular que permita crecer y añadir funciones sin rediseñarla.

## 3. Diseño
<img width="445" height="688" alt="image" src="https://github.com/user-attachments/assets/9b480ba5-3539-4612-8322-c60a993b9a99" />


## 4. Implementación

public class Alumno {
  public Alumno(String ana, int par, double par1) {
    private String nombre;
    private int edad;
    private double notaFinal;
  }
  public void alumno(String nombre, int edad, double notaFinal) {
    this.nombre = nombre;
    this.edad = edad;
    this.notaFinal = notaFinal;
  }
  public void mostrardatos() {
    System.out.println("Alumno: " + nombre + ", Edad:" + edad + ", Nota Final:" +
    notaFinal);
  }
  public boolean aprobado() {
    if (notaFinal >= 5.0) {
      return true;
    } else {
      return false;
    }
  }
  public void mensajeFinal() {
    if (aprobado()) {
      System.out.println("felicidades " + nombre + " aprobaste!");
    } else {
      System.out.println("Lo siento " + nombre + " no aprobaste");
    }
  }
  class Curso {
    Curso(String programacion, Alumno[] lista1) {
    }
      private String nombreCurso;
      private Alumno[] lista;
      public void Curso(String nombreCurso, Alumno[] lista) {
      this.nombreCurso = nombreCurso;
      this.lista = lista;
    }
    public void mostrarTodo() {
    System.out.println("curso: " + nombreCurso);
    for (Alumno a : lista) {
    a.mostrardatos();
    a.mensajeFinal();
    }
  }
  public void main(String[] args) {
    Alumno a1 = new Alumno("Ana", 18, 6.5);
    Alumno a2 = new Alumno("Pedro", 19, 4.3);
    Alumno a3 = new Alumno("Lucia", 17, 8.7);
    Alumno[] lista = {a1, a2, a3};
    Curso c1 = new Curso("Programacion", lista);
    c1.mostrarTodo();
  }
}

## 5. Plan de pruebas del sistema
5. Plan de pruebas del sistema

Las pruebas se diseñan a partir de los requisitos, de forma que cada uno tenga al menos una prueba asociada.

P01	RF1	Dar de alta, modificar y dar de baja un cliente.	Los cambios quedan guardados correctamente.
P02	RF2	Abrir una cuenta a un cliente y consultarla.	La cuenta aparece asociada al cliente.
P03	RF3	Emitir una tarjeta y bloquearla.	La tarjeta cambia a estado bloqueado.
P04	RF4	Registrar un préstamo.	El préstamo queda asociado al cliente.
P05	RF5	Hacer una transferencia mayor que el saldo disponible.	Se rechaza y los saldos no cambian.
P06	RF6	Registrar una reclamación y cambiar su estado.	Se puede seguir su evolución.
P07	RF7	Acceder a una función sin tener permiso.	El sistema deniega el acceso.
P08	RF8	Generar un informe y exportarlo a PDF y Excel.	Ambos archivos se abren con los datos correctos.
P09	RNF1	Iniciar sesión sin el segundo factor y revisar el cifrado.	No se permite el acceso y los datos están cifrados.
P10	RNF2	Modificar un dato de un cliente y revisar la auditoría.	Constan el usuario, la fecha y la acción.
P11	RNF3	Revisar el tratamiento de datos frente a la normativa.	No se detectan incumplimientos.
P12	RNF4	Prueba de carga con 500 usuarios simultáneos.	Respuesta en menos de 2 segundos.
P13	RNF5	Monitorizar el servicio y restaurar una copia de seguridad.	Disponibilidad del 99,9 % y datos recuperados.
P14	RNF6	Un empleado nuevo usa el sistema tras la formación.	Realiza las tareas básicas sin ayuda.
P15	RNF7	Añadir un módulo de prueba.	Se integra sin modificar los existentes.

### 5.1. Pruebas de aceptación


## 7. Los diccionarios de datos
