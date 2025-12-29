# ?? BlueTravel - Sistema de Reservas Turísticas

![.NET](https://img.shields.io/badge/.NET-9.0-blue)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-MVC-green)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-purple)
![Stripe](https://img.shields.io/badge/Stripe-Payments-blue)
![License](https://img.shields.io/badge/license-MIT-green)

Sistema profesional de gestión de reservas turísticas para la región de Guanacaste, Costa Rica. Desarrollado con ASP.NET Core 9.0 y arquitectura moderna.

---

## ? Características Principales

### ?? Gestión de Hospedajes
- CRUD completo de hoteles y hospedajes
- Sistema de disponibilidad en tiempo real
- Cálculo dinámico de precios
- Restricciones de capacidad y validaciones
- Gestión de check-in/check-out

### ??? Tours y Excursiones
- Catálogo completo de tours
- Gestión de cupos y reservas
- Precios diferenciados (adultos/niños/seniors)
- Niveles de dificultad y edad mínima
- Sistema de confirmación

### ?? Sistema de Reservas
- Creación de reservas intuitiva
- Tracking de estados (Pendiente, Confirmada, Cancelada, Completada)
- Validaciones de disponibilidad
- Gestión diferenciada admin/cliente
- Historial completo de cambios

### ?? Procesamiento de Pagos
- ? **Integración con Stripe** (modo TEST gratuito)
- ? Múltiples métodos: Tarjeta, SINPE Móvil, PayPal
- ? Comprobantes digitales descargables
- ? Sistema de reembolsos para administradores
- ? Trazabilidad completa de transacciones
- ? Dashboard de estadísticas

### ?? Gestión de Usuarios
- Autenticación con ASP.NET Core Identity
- Sistema de roles (Admin/Cliente)
- Registro y login seguros
- Gestión de permisos granular

### ?? Panel Administrativo
- Dashboard con estadísticas en tiempo real
- Gestión completa de contenido
- Panel de Stripe integrado
- Reportes de ingresos y ocupación
- Gestión de reseñas

### ?? UX/UI Moderna
- Diseño responsive con Bootstrap 5
- Animaciones suaves con AOS
- Gradientes y efectos modernos
- Optimizado para móviles
- Accesibilidad WCAG

---

## ?? Tecnologías Utilizadas

### Backend
- **Framework**: ASP.NET Core 9.0 MVC
- **ORM**: Entity Framework Core
- **Base de Datos**: SQL Server
- **Autenticación**: ASP.NET Core Identity
- **Logging**: ILogger integrado

### Frontend
- **UI Framework**: Bootstrap 5.3
- **Iconos**: Bootstrap Icons + FontAwesome 6
- **Animaciones**: AOS (Animate On Scroll)
- **Fuentes**: Google Fonts (Poppins)

### Servicios Externos
- **Pagos**: Stripe.NET (v49.0)
- **Imágenes**: Unsplash API

### Arquitectura
- **Patrón**: MVC con Servicios de Negocio
- **Inyección de Dependencias**: Microsoft.Extensions.DependencyInjection
- **Separación de Responsabilidades**: Controllers ? Services ? Data

---

## ?? Requisitos Previos

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- [SQL Server](https://www.microsoft.com/sql-server) (LocalDB o Express)
- [Visual Studio 2022](https://visualstudio.microsoft.com/) o [VS Code](https://code.visualstudio.com/)
- Cuenta de Stripe (para pagos - modo TEST gratuito)

---

## ?? Instalación y Configuración

### 1. Clonar el Repositorio
```bash
git clone https://github.com/tu-usuario/bluetravel.git
cd bluetravel
```

### 2. Configurar Cadena de Conexión

Edita `appsettings.json`:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=TU_SERVIDOR;Database=BlueTravel;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

### 3. Configurar Stripe (Opcional pero Recomendado)

1. Crea una cuenta en [Stripe](https://stripe.com)
2. Obtén tus claves de prueba (Dashboard ? Developers ? API Keys)
3. Agrega las claves en `appsettings.json`:

```json
{
  "Stripe": {
    "PublishableKey": "pk_test_TU_CLAVE_PUBLICA",
    "SecretKey": "sk_test_TU_CLAVE_SECRETA"
  }
}
```

### 4. Aplicar Migraciones

```bash
cd BlueTravel
dotnet ef database update
```

### 5. Ejecutar la Aplicación

```bash
dotnet run
```

Navega a: `https://localhost:5001` o `http://localhost:5000`

---

## ?? Usuarios de Prueba

### Administrador
- **Email**: `admin@bluetravel.com`
- **Password**: `Admin123!`

### Cliente
Regístrate normalmente en `/Account/Register`

---

## ??? Estructura del Proyecto

```
BlueTravel/
??? Controllers/          # Controladores MVC
?   ??? AdminController.cs
?   ??? PagosController.cs
?   ??? ReservasController.cs
?   ??? ...
??? Models/              # Modelos de datos
?   ??? Hospedaje.cs
?   ??? Tour.cs
?   ??? Pago.cs
?   ??? ...
??? Services/            # Lógica de negocio
?   ??? IPrecioService.cs
?   ??? IStripeService.cs
?   ??? INotificacionService.cs
?   ??? ...
??? Data/                # Contexto y migraciones
?   ??? ApplicationDbContext.cs
?   ??? Migrations/
??? Views/               # Vistas Razor
?   ??? Home/
?   ??? Pagos/
?   ??? ...
??? wwwroot/            # Archivos estáticos
    ??? css/
    ??? js/
    ??? images/
```

---

## ?? Seguridad Implementada

- ? **HTTPS** forzado en producción
- ? **Protección CSRF** con AntiForgeryToken
- ? **Validación de entrada** con Data Annotations
- ? **Autenticación y Autorización** con Identity
- ? **Enmascaramiento de tarjetas** (solo últimos 4 dígitos)
- ? **Logging completo** de transacciones
- ? **Validación de propiedad** de recursos

---

## ?? Proceso de Pago

### Flujo Completo

```
1. Cliente crea RESERVA
   ?
2. Ve botón "PAGAR AHORA"
   ?
3. Completa formulario de pago
   ?
4. Sistema procesa con Stripe
   ?
5. Pago exitoso:
   - Crea registro de Pago
   - Actualiza Reserva.Estado = "Confirmada"
   - Asocia Pago con Reserva
   - Envía notificación
   ?
6. Cliente recibe comprobante
```

### Tarjetas de Prueba (Modo TEST)

| Número | Resultado |
|--------|-----------|
| `4242 4242 4242 4242` | ? Pago exitoso |
| `4000 0000 0000 0002` | ? Pago rechazado |
| `4000 0000 0000 9995` | ?? Fondos insuficientes |

**CVV**: Cualquier 3 dígitos  
**Fecha**: Cualquier fecha futura

---

## ?? Capturas de Pantalla

### Página de Inicio
![Home](docs/screenshots/home.png)

### Catálogo de Hospedajes
![Hospedajes](docs/screenshots/hospedajes.png)

### Proceso de Pago
![Pago](docs/screenshots/pago.png)

### Dashboard Admin
![Dashboard](docs/screenshots/dashboard.png)

---

## ?? Testing

### Ejecutar Tests Unitarios
```bash
dotnet test
```

### Tests de Integración
```bash
dotnet test --filter Category=Integration
```

---

## ?? Roadmap

- [ ] Testing unitario completo
- [ ] Exportar reportes a PDF/Excel
- [ ] Gráficos con Chart.js
- [ ] Sistema de cupones de descuento
- [ ] Notificaciones email reales (SendGrid)
- [ ] API REST para app móvil
- [ ] Sistema de reseñas con moderación
- [ ] Multi-idioma (i18n)
- [ ] PWA (Progressive Web App)

---

## ?? Contribuir

1. Fork el proyecto
2. Crea tu rama (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

---

## ?? Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

---

## ????? Autor

**Tu Nombre**
- Email: tu@email.com
- GitHub: [@tu-usuario](https://github.com/tu-usuario)
- LinkedIn: [Tu Perfil](https://linkedin.com/in/tu-perfil)

---

## ?? Agradecimientos

- [Bootstrap](https://getbootstrap.com/)
- [Stripe](https://stripe.com/)
- [Unsplash](https://unsplash.com/)
- [FontAwesome](https://fontawesome.com/)
- [AOS Library](https://michalsnik.github.io/aos/)

---

## ?? Soporte

Si tienes preguntas o problemas:
- Abre un [Issue](https://github.com/tu-usuario/bluetravel/issues)
- Envía un email a: soporte@bluetravel.com

---

<div align="center">

**Hecho con ?? en Costa Rica ????**

[? Volver arriba](#-bluetravel---sistema-de-reservas-turísticas)

</div>
#   B l u e T r a v e l  
 