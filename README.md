# software-fj-poo
Sistema Integral de Gestión de Clientes, Servicios y Reservas — Software FJAplicación desarrollada en Python aplicando Programación Orientada a Objetos (POO) pura, gestión de datos en memoria principal (sin motores de bases de datos), sobrecarga de métodos y manejo avanzado de excepciones con auditoría continua en archivo plano (software_fj.log).Institución: Universidad Nacional Abierta y a Distancia (UNAD) — ECBTIPrograma: Ingeniería de SistemasCurso: Programación (Código: 213023) — Fase 4Estudiante: Nicolas Andres Garcia De AvilaTutor: Frank Rodriguez AchuryTabla de ContenidosDescripción del Problema y AlcanceArquitectura y Pilares de POO ImplementadosDiagrama de Clases UMLJerarquía de Excepciones y Auditoría en LogsEstructura del RepositorioRequisitos e Instrucciones de EjecuciónSimulación de Operaciones y Validación Secuencial1. Descripción del Problema y AlcanceLa empresa tecnológica Software FJ requiere administrar sus clientes, su portafolio de servicios especializados y el ciclo de vida de sus reservas sin depender de motores de bases de datos externos.Toda la persistencia operativa se gestiona en memoria mediante colecciones de objetos encapsuladas (__clientes, __servicios, __reservas), garantizando continuidad ininterrumpida ante fallos de entrada, reglas de negocio infringidas o errores de cálculo, mientras que el uso de archivos en disco se limita exclusivamente al registro de auditoría y trazabilidad de errores en software_fj.log.2. Arquitectura y Pilares de POO ImplementadosPilar / Técnica POOImplementación en el ProyectoClases InvolucradasAbstracciónDefinición de contratos obligatorios mediante abc.ABC y @abstractmethod, impidiendo la instanciación directa de entidades incompletas.EntidadSistema, ServicioEncapsulaciónAtributos sensibles privados con doble guion bajo (__nombre, __documento, __correo, __telefono) protegidos mediante decoradores @property y @setter con validaciones estrictas.Cliente, SistemaSoftwareFJHerencia y PolimorfismoEspecialización de tres líneas de negocio que sobrescriben calcular_costo(), describir() y validar_parametros(). La clase Reserva opera sobre la abstracción Servicio sin condicionales de tipo.ReservaSala, AlquilerEquipo, AsesoriaEspecializadaSobrecarga de MétodosImplementada mediante @singledispatchmethod en Servicio.calcular_costo_final(ajuste, duracion_horas), adaptando la liquidación según el tipo de ajuste recibido (None, int/float o dict).ServicioMáquina de EstadosControl estricto de transiciones del ciclo de vida de una reserva (PENDIENTE $\rightarrow$ CONFIRMADA $\rightarrow$ PROCESADA / CANCELADA).Reserva, EstadoReservaDetalle de Sobrecarga Tarifaria (@singledispatchmethod)El método calcular_costo_final(ajuste, duracion_horas) soporta tres comportamientos distintos:ajuste = None: Retorna el costo base polimórfico calculado por el servicio especializado.ajuste = float | int: Aplica un porcentaje de descuento directo validando que esté en el rango $[0, 99]$.ajuste = dict: Procesa descuentos e impuestos compuestos mediante las claves {"impuesto": float, "descuento": float}.3. Diagrama de Clases UMLclassDiagram
    class EntidadSistema {
        <<abstract>>
        #_id_entidad: str
        #_fecha_registro: datetime
        +validar()* bool
        +obtener_resumen()* dict
    }

    class Cliente {
        -__nombre: str
        -__documento: str
        -__correo: str
        -__telefono: str
        +validar() bool
        +obtener_resumen() dict
    }

    class Servicio {
        <<abstract>>
        #_nombre: str
        #_tarifa_hora: float
        #_disponible: bool
        +verificar_disponibilidad() None
        +calcular_costo(duracion_horas)* float
        +describir()* str
        +validar_parametros()* bool
        +calcular_costo_final(ajuste, duracion_horas) float
    }

    class ReservaSala {
        -_capacidad_personas: int
        -_incluye_audiovisual: bool
        +calcular_costo(duracion_horas) float
        +describir() str
    }

    class AlquilerEquipo {
        -_categoria: str
        -_cantidad_unidades: int
        -_con_seguro: bool
        +calcular_costo(duracion_horas) float
        +describir() str
    }

    class AsesoriaEspecializada {
        -_especialidad: str
        -_nivel_consultor: str
        +calcular_costo(duracion_horas) float
        +describir() str
    }

    class Reserva {
        -_cliente: Cliente
        -_servicio: Servicio
        -_duracion_horas: int
        -_estado: EstadoReserva
        -_costo_final: float
        +confirmar() None
        +cancelar(motivo) None
        +procesar(ajuste_tarifa) float
    }

    class SistemaSoftwareFJ {
        -__clientes: list~Cliente~
        -__servicios: list~Servicio~
        -__reservas: list~Reserva~
        +logger: LoggerSistema
        +registrar_cliente(cliente) bool
        +agregar_servicio(servicio) bool
        +crear_reserva(...) Reserva
    }

    class LoggerSistema {
        -_ruta: Path
        +info(origen, mensaje) None
        +advertencia(origen, mensaje) None
        +error(origen, exc) None
    }

    EntidadSistema <|-- Cliente
    EntidadSistema <|-- Servicio
    EntidadSistema <|-- Reserva
    Servicio <|-- ReservaSala
    Servicio <|-- AlquilerEquipo
    Servicio <|-- AsesoriaEspecializada
    Reserva o-- Cliente
    Reserva o-- Servicio
    SistemaSoftwareFJ *-- Cliente
    SistemaSoftwareFJ *-- Servicio
    SistemaSoftwareFJ *-- Reserva
    SistemaSoftwareFJ *-- LoggerSistema
4. Jerarquía de Excepciones y Auditoría en LogsToda excepción del negocio hereda de SoftwareFJError y posee un código estandarizado que se persiste en software_fj.log:Excepción PersonalizadaCódigo InternoCondición que la DisparaDatosInvalidosErrorERR_DATOS_INVALIDOSCorreo malformado, documento/teléfono fuera de rango, capacidad negativa o categoría inexistente.ParametroFaltanteErrorERR_PARAMETRO_FALTANTEIdentificadores vacíos, nombres nulos o ausencia de cliente/servicio al crear una reserva.OperacionNoPermitidaErrorERR_OPERACION_NO_PERMITIDAClientes o servicios duplicados, procesamiento de reservas no confirmadas o cancelación de reservas liquidadas.ReservaInvalidaErrorERR_RESERVA_INVALIDADuraciones no enteras, fuera del rango de 1 a 720 horas o errores críticos encadenados.ServicioNoDisponibleErrorERR_SERVICIO_NO_DISPONIBLEIntento de confirmar o procesar un servicio marcado con disponible=False.CalculoInconsistenteErrorERR_CALCULO_INCONSISTENTEDescuentos $\ge 100\%$, montos negativos o parámetros de impuesto/descuento no numéricos.Estructuras de Control Implementadastry / except / else: Aplicado en Reserva.confirmar(), SistemaSoftwareFJ.registrar_cliente() y SistemaSoftwareFJ.agregar_servicio(), asegurando que la mutación de estado ocurra únicamente si todas las validaciones pasan sin error.try / except / finally: Aplicado en Reserva.procesar() para garantizar que cada intento de liquidación deje un registro de cierre (EXITOSO o FALLIDO) en el archivo .log.Encadenamiento (raise ... from exc): Preserva la excepción nativa original (ValueError, TypeError) dentro de __cause__ al convertir tarifas, duraciones y parámetros financieros.5. Estructura del Repositoriosoftware-fj-poo/
├── software_fj.py              # Sistema principal, clases POO, excepciones y simulación de 12 operaciones
├── validacion_secuencial.py    # Script de pruebas unitarias incrementales por segmentos (5 etapas)
├── README.md                   # Documentación técnica del proyecto
└── software_fj.log             # Archivo de auditoría (generado automáticamente al ejecutar)
6. Requisitos e Instrucciones de EjecuciónRequisitos: Python 3.10 o superior (no requiere instalación de dependencias externas ni bases de datos).Ejecución del Sistema Principal (Simulación de 12 Operaciones)git clone https://github.com/[tu-usuario]/software-fj-poo.git
cd software-fj-poo
python software_fj.py
Ejecución de Validación Secuencial por Segmentospython validacion_secuencial.py
7. Simulación de Operaciones y Validación SecuencialAl ejecutar software_fj.py, el sistema ejecuta de manera continua 12 operaciones completas:Registro válido de cliente corporativo (CLI-01).Registro válido de segundo cliente (CLI-02).Rechazo controlado de cliente con documento corto y correo sin @ (DatosInvalidosError).Rechazo controlado de cliente con documento duplicado (OperacionNoPermitidaError).Creación polimórfica de 3 servicios especializados (ReservaSala, AlquilerEquipo, AsesoriaEspecializada).Rechazo controlado de sala con capacidad negativa (DatosInvalidosError).Registro de servidor en catálogo marcado como inactivo (disponible=False).Reserva de sala por jornada completa (8h) con sobrecarga dict (IVA 19% y descuento 10%).Reserva de asesoría de arquitecto con sobrecarga float (descuento directo del 15%).Reserva de equipos con póliza de seguro y sobrecarga None (sin ajustes adicionales).Bloqueo controlado al intentar confirmar una reserva sobre un servicio inactivo (ServicioNoDisponibleError).Cancelación auditada de reserva (WARNING) y captura de cálculo con impuesto corrupto preservando la causa raíz (CalculoInconsistenteError $\leftarrow$ ValueError).
