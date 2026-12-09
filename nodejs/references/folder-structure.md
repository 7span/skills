# Folder structure

Every request should pass through the same predictable chain: route → middleware → controller → service (owns its own data access via Prisma).

```
src/
├── app.ts                       # Express app assembly: middleware order, route mounting.
├── server.ts                    # Entry point: starts the HTTP server, reads port/env, calls app.ts
├── routes/                      # One file per resource, only route→controller wiring
│   ├── index.ts                 # Mounts all routers under their base paths
│   ├── users.routes.ts
│   └── orders.routes.ts
├── controllers/                 # Parses req, calls a service, shapes the res. No business logic, no direct DB access
│   ├── users.controller.ts
│   └── orders.controller.ts
├── services/                    # Business logic AND data access: calls Prisma directly. Framework-agnostic: no req/res here
│   ├── users.service.ts
│   └── orders.service.ts
├── middlewares/
│   ├── auth.middleware.ts       # Authentication: verifies identity, attaches req.user
│   ├── rbac.middleware.ts       # Authorization: checks req.user's role/permissions against the route if required
│   ├── error-handler.middleware.ts  # Single centralized error handler, mounted last
│   └── validate.middleware.ts   # Request schema validation (e.g. zod/joi), runs before the controller
├── lib/                         # Shared infrastructure clients, one per concern
│   ├── prisma.ts                # Single PrismaClient instance, imported everywhere else needs it
│   ├── logger.ts                # Single configured logger instance
│   └── mailer.ts                # Email transport + EJS template rendering
├── emails/                      # EJS email templates, one file per email type
│   ├── welcome.ejs
│   └── password-reset.ejs
├── config/
│   └── env.ts                   # Single place that reads process.env; everything else imports from here
├── types/                       # Shared TypeScript types/interfaces (request augmentation, DTOs)
└── errors/                      # Custom error classes (NotFoundError, ForbiddenError, ...) thrown by services, mapped to status codes by error-handler.middleware.ts

prisma/
├── schema.prisma
├── migrations/
└── seed.ts
```
