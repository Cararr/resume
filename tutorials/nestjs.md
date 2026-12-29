# NestJS — podstawy

NestJS to framework Node.js do budowy API. Porządkuje kod w moduły, kontrolery i serwisy, a zależności wstrzykuje automatycznie. Działa na Express albo Fastify i dobrze łączy się z TypeScriptem, TypeORM, JWT i walidacją DTO.

Ten plik jest ściągą pod start i pod rozmowę. Na CV NestJS jest na poziomie dobrym, więc celem jest pewne omówienie architektury, cyklu requestu, REST API, walidacji i uwierzytelniania.

Powiązany materiał: [postgres.md](./postgres.md), [typeorm.md](./typeorm.md).

## Czym jest NestJS

W czystym Expressie sam składasz routing, walidację i dostęp do bazy. NestJS daje gotowy szkielet:

- **moduł** grupuje jedną część aplikacji, np. zamówienia,
- **kontroler** przyjmuje HTTP i zwraca odpowiedź,
- **serwis** trzyma logikę biznesową,
- **provider** to klasa, którą Nest potrafi utworzyć i wstrzyknąć,
- **dependency injection** podaje zależności przez konstruktor.

Dzięki temu kontroler zostaje cienki, a logika da się testować bez stawiania całego serwera.

Typowy przepływ w REST API:

1. klient woła `POST /orders`,
2. kontroler odbiera DTO,
3. guard sprawdza JWT i rolę,
4. pipe waliduje dane,
5. serwis zapisuje zamówienie przez TypeORM,
6. klient dostaje JSON.

## Moduł, kontroler, serwis

Moduł jest pudełkiem na jedną funkcję aplikacji.

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { Order } from './order.entity';
import { OrdersController } from './orders.controller';
import { OrdersService } from './orders.service';

@Module({
  imports: [TypeOrmModule.forFeature([Order])],
  controllers: [OrdersController],
  providers: [OrdersService],
  exports: [OrdersService],
})
export class OrdersModule {}
```

- `imports` — inne moduły, z których korzystasz,
- `controllers` — klasy HTTP,
- `providers` — serwisy i inne zależności,
- `exports` — to, co inne moduły mogą wstrzyknąć.

Kontroler opisuje endpointy. Serwis wykonuje pracę.

```typescript
import { Body, Controller, Get, Param, Post, Query } from '@nestjs/common';
import { CreateOrderDto } from './dto/create-order.dto';
import { ListOrdersDto } from './dto/list-orders.dto';
import { OrdersService } from './orders.service';

@Controller('orders')
export class OrdersController {
  constructor(private readonly ordersService: OrdersService) {}

  @Get()
  findMany(@Query() query: ListOrdersDto) {
    return this.ordersService.findMany(query);
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.ordersService.findOne(id);
  }

  @Post()
  create(@Body() dto: CreateOrderDto) {
    return this.ordersService.create(dto);
  }
}
```

```typescript
import { Injectable, NotFoundException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Order } from './order.entity';
import { CreateOrderDto } from './dto/create-order.dto';
import { ListOrdersDto } from './dto/list-orders.dto';

@Injectable()
export class OrdersService {
  constructor(
    @InjectRepository(Order)
    private readonly ordersRepository: Repository<Order>,
  ) {}

  async findMany(query: ListOrdersDto) {
    return this.ordersRepository.find({
      where: {
        ...(query.userId ? { userId: query.userId } : {}),
        ...(query.status ? { status: query.status } : {}),
      },
      order: { createdAt: 'DESC' },
      take: query.limit,
      skip: (query.page - 1) * query.limit,
    });
  }

  async findOne(id: string) {
    const order = await this.ordersRepository.findOne({
      where: { id },
      relations: { items: true },
    });
    if (!order) throw new NotFoundException('Order not found');
    return order;
  }

  async create(dto: CreateOrderDto) {
    const order = this.ordersRepository.create(dto);
    return this.ordersRepository.save(order);
  }
}
```

`@Injectable()` mówi Nestowi, że klasę można wstrzykiwać. `@Controller('orders')` ustawia prefix ścieżki. `@Get()`, `@Post()`, `@Patch()`, `@Delete()` mapują metody HTTP. Encja `Order` jest ta sama co w [typeorm.md](./typeorm.md): ma m.in. `userId`, `status` i `createdAt`.

Jeśli serwis z `OrdersModule` ma być dostępny w `PaymentsModule`, eksportujesz go i importujesz `OrdersModule`. Sam provider nie wychodzi poza swój moduł.

## Dependency injection

Zamiast tworzyć zależności przez `new`, deklarujesz je w konstruktorze. Nest sam składa graf obiektów.

```typescript
constructor(
  private readonly ordersService: OrdersService,
  private readonly paymentsService: PaymentsService,
) {}
```

Zalety:

- serwis dostaje gotowe repozytorium albo inny serwis,
- w teście podstawiasz atrapę,
- jedna instancja serwisu może być współdzielona w aplikacji.

Domyślny zakres providera to singleton: jedna instancja na cały proces. Request scope istnieje, ale na start wystarczy znać singleton.

Gdy Nest nie może znaleźć zależności, aplikacja nie wstanie. Częsty powód: brak `providers`, brak `exports` albo brak `TypeOrmModule.forFeature()`.

## Cykl requestu

Request w NestJS idzie stałą kolejką:

1. middleware,
2. guards,
3. interceptors — przed kontrolerem,
4. pipes,
5. kontroler,
6. serwis,
7. interceptors — po kontrolerze,
8. exception filters,
9. odpowiedź HTTP.

Co robi każda warstwa:

| Warstwa | Rola |
|---|---|
| Middleware | surowy request, np. logger, cookies |
| Guard | czy wolno wejść: JWT, rola |
| Interceptor | opakowanie requestu i odpowiedzi: log, mapowanie, timeout |
| Pipe | walidacja i transformacja danych wejściowych |
| Filter | zamiana wyjątku na odpowiedź HTTP |

Kolejność ma znaczenie. Guard działa przed pipe, więc najpierw sprawdzasz dostęp, potem walidujesz body. Interceptor może zmierzyć czas całego handlera, bo obejmuje też odpowiedź.

## DTO i walidacja

DTO (Data Transfer Object) opisuje dane, które wolno przyjąć albo zwrócić. Encja opisuje tabelę. Te dwa modele często są podobne, ale nie muszą być takie same.

```typescript
import { Type } from 'class-transformer';
import { IsArray, IsInt, IsString, Min, ValidateNested } from 'class-validator';

class CreateOrderItemDto {
  @IsString()
  productId: string;

  @IsInt()
  @Min(1)
  quantity: number;
}

export class CreateOrderDto {
  @IsString()
  userId: string;

  @IsArray()
  @ValidateNested({ each: true })
  @Type(() => CreateOrderItemDto)
  items: CreateOrderItemDto[];
}
```

Żeby dekoratory zadziałały, włączasz globalny `ValidationPipe`:

```typescript
import { ValidationPipe } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    }),
  );
  await app.listen(3000);
}

bootstrap();
```

- `whitelist` usuwa pola spoza DTO,
- `forbidNonWhitelisted` zwraca błąd, gdy klient przyśle obce pole,
- `transform` zamienia zwykły obiekt na instancję DTO i typy z query, np. string `'1'` na liczbę.

Walidacja w DTO daje czytelny błąd `400`. Ograniczenia w Postgresie nadal pilnują spójności w bazie. Obie warstwy są potrzebne.

## REST API

REST opiera endpointy o zasoby, nie o nazwy akcji.

| Metoda | Ścieżka | Znaczenie |
|---|---|---|
| `GET` | `/orders` | lista |
| `GET` | `/orders/:id` | jeden rekord |
| `POST` | `/orders` | utworzenie |
| `PATCH` | `/orders/:id` | częściowa zmiana |
| `DELETE` | `/orders/:id` | usunięcie |

Dobre praktyki:

- lista przyjmuje filtry, sortowanie i paginację w query,
- tworzenie zwraca `201` i utworzony zasób,
- brak rekordu to `404`,
- brak uprawnień to `403`,
- brak albo zły token to `401`,
- błąd walidacji to `400`.

NestJS sam ustawia część kodów: `@Post()` domyślnie zwraca `201`, a rzucony `NotFoundException` zamienia się na `404`.

Przykład listy z query:

```typescript
import { Type } from 'class-transformer';
import { IsIn, IsInt, IsOptional, IsString, Max, Min } from 'class-validator';

export class ListOrdersDto {
  @IsOptional()
  @IsString()
  userId?: string;

  @IsOptional()
  @IsIn(['new', 'paid', 'cancelled'])
  status?: 'new' | 'paid' | 'cancelled';

  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  page = 1;

  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  @Max(100)
  limit = 20;
}
```

## Wyjątki

W serwisie rzucasz wyjątki HTTP, a Nest zamienia je na odpowiedź.

```typescript
import { ForbiddenException, Injectable, NotFoundException } from '@nestjs/common';

if (!order) throw new NotFoundException('Order not found');
if (order.userId !== currentUser.id) throw new ForbiddenException();
```

Najczęstsze klasy:

- `BadRequestException` — `400`,
- `UnauthorizedException` — `401`,
- `ForbiddenException` — `403`,
- `NotFoundException` — `404`,
- `ConflictException` — `409`, np. zajęty email.

Nie zwracaj klientowi stack trace ani surowego błędu bazy. Unikalny email, który już istnieje, lepiej zamienić na `ConflictException`.

## Konfiguracja

Hasła i hosty bazy trzymasz w zmiennych środowiskowych, nie w kodzie.

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { TypeOrmModule } from '@nestjs/typeorm';

@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),
    TypeOrmModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        type: 'postgres',
        host: config.get('DB_HOST'),
        port: Number(config.get('DB_PORT')),
        username: config.get('DB_USER'),
        password: config.get('DB_PASSWORD'),
        database: config.get('DB_NAME'),
        autoLoadEntities: true,
        synchronize: false,
      }),
    }),
  ],
})
export class AppModule {}
```

`forRootAsync` czeka na konfigurację i dopiero wtedy łączy się z bazą. Lokalnie wartości biorą się z `.env`, na serwerze ze środowiska procesu albo Dockera.

## JWT i role

JWT to podpisany token. Serwer po zalogowaniu wydaje token, a klient wysyła go w nagłówku:

```http
Authorization: Bearer <token>
```

W tokenie zwykle siedzi `sub` (id użytkownika) i rola. Serwer sprawdza podpis i datę ważności. Token jest zakodowany, nie zaszyfrowany: nie wkładaj do niego hasła ani innych sekretów.

Typowy układ:

1. `POST /auth/login` sprawdza email i hasło,
2. serwer zwraca `accessToken` i `refreshToken`,
3. access token żyje krótko, np. 15 minut,
4. refresh token żyje dłużej i służy do wydania nowego access tokena,
5. guard na chronionych endpointach wymaga ważnego access tokena.

Hasło w bazie trzymasz jako hash, np. bcrypt albo argon2. Przy logowaniu porównujesz hash, nie zapisujesz hasła jawnie.

Guard JWT:

```typescript
import { CanActivate, ExecutionContext, Injectable, UnauthorizedException } from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';

@Injectable()
export class JwtAuthGuard implements CanActivate {
  constructor(private readonly jwtService: JwtService) {}

  async canActivate(context: ExecutionContext) {
    const request = context.switchToHttp().getRequest();
    const header = request.headers.authorization;
    const token = header?.startsWith('Bearer ') ? header.slice(7) : null;
    if (!token) throw new UnauthorizedException();

    try {
      request.user = await this.jwtService.verifyAsync(token);
      return true;
    } catch {
      throw new UnauthorizedException();
    }
  }
}
```

Guard ról czyta użytkownika ustawionego wcześniej przez guard JWT:

```typescript
import { CanActivate, ExecutionContext, Injectable } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { ROLES_KEY } from './roles.decorator';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}

  canActivate(context: ExecutionContext) {
    const roles = this.reflector.getAllAndOverride<string[]>(ROLES_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);
    if (!roles?.length) return true;

    const request = context.switchToHttp().getRequest();
    return roles.includes(request.user.role);
  }
}
```

```typescript
import { SetMetadata } from '@nestjs/common';

export const ROLES_KEY = 'roles';
export const Roles = (...roles: string[]) => SetMetadata(ROLES_KEY, roles);
```

```typescript
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles('admin')
@Get()
findMany(@Query() query: ListOrdersDto) {
  return this.ordersService.findMany(query);
}
```

`401` oznacza: nie wiem, kim jesteś. `403` oznacza: wiem, kim jesteś, ale nie masz prawa.

Refresh token warto trzymać w bazie w postaci hasha i unieważniać przy wylogowaniu. Sam JWT bez zapisu po stronie serwera trudniej odwołać przed końcem ważności.

W wielu projektach NestJS używa się też `@nestjs/passport` i strategii `passport-jwt`. Idea zostaje ta sama: wyciągnąć token, sprawdzić podpis, ustawić `request.user`.

## Guards, pipes, interceptors — kiedy czego użyć

- **Guard** — autoryzacja i uwierzytelnianie.
- **Pipe** — walidacja `body`, `query`, `param`.
- **Interceptor** — logowanie czasu, mapowanie odpowiedzi, opakowanie wyniku w `{ data }`.
- **Filter** — jednolity format błędów.

Przykład interceptora, który owija odpowiedź:

```typescript
import { CallHandler, ExecutionContext, Injectable, NestInterceptor } from '@nestjs/common';
import { map } from 'rxjs/operators';

@Injectable()
export class WrapResponseInterceptor implements NestInterceptor {
  intercept(_context: ExecutionContext, next: CallHandler) {
    return next.handle().pipe(map((data) => ({ data })));
  }
}
```

Na start nie musisz pisać własnych interceptorów. Warto wiedzieć, że istnieją i że działają przed kontrolerem oraz po nim.

## Przykładowy moduł zamówień

Składając NestJS, TypeORM i Postgres, jeden feature wygląda tak:

```text
orders/
  dto/create-order.dto.ts
  dto/list-orders.dto.ts
  order.entity.ts
  orders.controller.ts
  orders.service.ts
  orders.module.ts
```

Odpowiedzialności:

- DTO pilnuje wejścia,
- kontroler mapuje HTTP na wywołanie serwisu,
- serwis robi logikę, transakcję i decyzje `404` / `403`,
- encja opisuje tabelę,
- moduł spina całość i eksportuje serwis, jeśli trzeba.

Zapis zamówienia z pozycjami idzie w transakcji, tak jak w [typeorm.md](./typeorm.md). Kontroler nie otwiera transakcji i nie składa SQL.

## Testy

Nest dobrze współpracuje z testami jednostkowymi, bo zależności wchodzą przez konstruktor.

```typescript
const service = new OrdersService(fakeOrdersRepository as never);
```

W teście serwisu podstawiasz atrapę repozytorium. W teście kontrolera podstawiasz atrapę serwisu. Test e2e stawia aplikację i woła prawdziwe endpointy HTTP.

Na rozmowie wystarczy umieć powiedzieć: logikę testuję w serwisie, HTTP w e2e, a bazę albo mockuję, albo stawiam testową w Dockerze.

## Najczęstsze błędy

1. Logika biznesowa w kontrolerze.
2. Brak `ValidationPipe` — DTO wtedy nic nie sprawdza.
3. Encja zwracana z hasłem albo hashem refresh tokena.
4. Provider niedodany do `providers` albo niewyeksportowany z modułu.
5. Brak `TypeOrmModule.forFeature()` — `@InjectRepository()` nie wstanie.
6. `synchronize: true` na produkcji.
7. Sprawdzanie roli w każdym serwisie zamiast w guardzie.
8. Access token bez krótkiego czasu życia i bez refresh.
9. Trzymanie sekretu JWT w kodzie.
10. Zwracanie `200` przy błędzie albo `404` przy braku uprawnień.

## Ściąga pod rozmowę

**Czym jest NestJS?**  
Framework Node.js z modułami, kontrolerami, serwisami i dependency injection. Służy głównie do API.

**Po co dzielić kontroler i serwis?**  
Kontroler obsługuje HTTP. Serwis trzyma logikę i dostęp do danych. Kod jest czytelniejszy i łatwiejszy do testowania.

**Czym jest moduł?**  
Pudełkiem na jedną część aplikacji. Importuje zależności, deklaruje kontrolery i providery, eksportuje to, co inne moduły mogą wstrzyknąć.

**Jak działa dependency injection?**  
Klasa deklaruje zależności w konstruktorze, a Nest sam je tworzy i podaje. W teście można je podmienić.

**Jaka jest kolejność requestu?**  
Middleware, guards, interceptors, pipes, kontroler, z powrotem interceptors, potem filtry wyjątków.

**Guard czy pipe?**  
Guard decyduje, czy request może iść dalej. Pipe sprawdza i przekształca dane wejściowe.

**Po co DTO?**  
Opisuje kontrakt API. Encja opisuje bazę. DTO waliduje to, co przychodzi od klienta.

**Jak działa JWT?**  
Po logowaniu serwer wydaje podpisany token. Klient wysyła go w `Authorization: Bearer`. Guard sprawdza podpis i ważność, potem ustawia użytkownika na requeście.

**Czym różni się 401 od 403?**  
`401` — brak poprawnego uwierzytelnienia. `403` — użytkownik jest znany, ale nie ma uprawnień.

**Po co refresh token?**  
Access token żyje krótko. Refresh pozwala wydać nowy access token bez ponownego wpisywania hasła.

**Gdzie walidować: DTO czy baza?**  
W obu miejscach. DTO daje szybki i czytelny błąd API. Baza pilnuje spójności niezależnie od tego, kto zapisuje dane.

## Minimum do zapamiętania

NestJS składa API z modułów, kontrolerów i serwisów. Request przechodzi przez guardy, pipe’y i interceptory. DTO waliduje wejście, JWT i role pilnują dostępu, a TypeORM zapisuje dane w PostgreSQL.

Jeśli umiesz rozpisać moduł `orders`, dodać walidację DTO, wyjaśnić cykl requestu i opisać login z access oraz refresh tokenem, masz solidną bazę pod rozmowę przy poziomie dobrym.
