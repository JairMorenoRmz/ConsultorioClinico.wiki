Descripción:
Clase Doctor:
Sus atributos son:
•	La clase Doctor cuenta con atributos de: 
•	idCounter: El cual será un contador estático para generar IDs únicos.
•	Id: El identificador único para el doctor.
•	nombreCompleto: Nombre completo del doctor.
•	Especialidad: Es la especialidad médica del doctor.
Los métodos son:
•	Doctor (String nombreCompleto, String especialidad) Para inicializar a un doctor con su nombre y su especialidad.
•	getId(), getNombreCompleto, getEspecialidad(), toString(): Métodos de acceso y representación textual.



Clase Paciente:
Los atributos son:
•	idCounter: Es el contador estático para generar IDs únicos.
•	Id: Identificador único que tendrá cada paciente.
nombreCompleto: Nombre completo del paciente.
Sus métodos son:
•	Paciente(String nombreCompleto): Es el constructor para inicializar el paciente.
•	getId(), getNombreCompleto(), toString(): Son los métodos de acceso y su representación textual.
Clase Cita:
Los atributos son:
•	idCounter: Es el contador estático para generar ID’s únicos.
•	Id: identificador único de la cita.
•	fechaHora: Fecha y hora de la cita la cual se programará.
•	Motivo: El motivo de la cita.
•	Doctor: Será el doctor asignado a la cita.
•	Paciente: El paciente asignado a la cita.
Sus métodos:
•	Cita(LocalDateTime fechaHora, String motivo, Doctor doctor, Paciente paciente): Cada uno con su propio constructor para así inicializar la cita.
•	getId(), getFechaHora(), getDoctor(), getPaciente(), toString(): Son los métodos del acceso y su representación.
 
Clase Administrador:
Atributos: 
•	Administradores: Almacena pares de identificador y contraseñas.
Métodos:
•	Autenticar (String id, String contraseña): Este verifica el user y password del administrador.
Clase consultorioMedico:
Atributos:
•	Doctores: La lista de objetos doctor.
•	Pacientes: La lista de objetos paciente.
•	Citas: La lista de objetos Cita.
•	Scanner: Para la entrada del usuario.
Métodos:
•	Main(String[] args): Es el método principal para funcionar el programa.
•	controlDeAcceso():, mostrarMenu(), altaDoctor(), altaPaciente(), crearCita(), mostrarCitas(),: Fueron mostrados para así lograr manejar prácticamente la lógica del sistema.
Lo que son las clases: Doctor, Paciente y Cita son de Asociación con ConsultorioMedico. Ya que conoce estos objetos y los maneja prácticamente.
“Administrador” es la agregación de consultorioMedico. Esto por la funcionalidad que tiene la clase de administrador para la autenticación.
