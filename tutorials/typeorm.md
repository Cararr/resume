# TypeORM — podstawy

TypeORM to ORM dla TypeScript i JavaScript. Mapuje klasy na tabele SQL: encja odpowiada tabeli, pole odpowiada kolumnie, a relacja odpowiada kluczowi obcemu. Zamiast pisać każde `SELECT` ręcznie, pracujesz na obiektach i repozytoriach. Gdy zapytanie jest złożone, schodzisz do QueryBuildera albo czystego SQL.

Ten plik jest ściągą pod start i pod rozmowę. Na CV TypeORM jest na poziomie dobrym, więc celem jest pewne omówienie encji, relacji, repozytoriów, migracji i transakcji w stacku NestJS + PostgreSQL.

Powiązany materiał: [postgres.md](./postgres.md), [nestjs.md](./nestjs.md).

## Czym jest ORM

ORM (Object-Relational Mapping) tłumaczy świat obiektów na świat tabel.

Bez ORM:

```sql
SELECT id, email FROM users WHERE id = $1;
```

Z TypeORM:

```typescript
const user = await usersRepository.findOneBy({ id: 1 });
```

ORM przyspiesza CRUD i pilnuje typów. Nadal musisz rozumieć SQL, indeksy i transakcje, bo TypeORM tylko generuje zapytania. Wolne albo błędne zapytanie zostaje wolnym albo błędnym zapytaniem.

W TypeORM są dwa style:

- **Data Mapper** — encja jest zwykłą klasą, a zapis i odczyt idą przez repozytorium. Ten styl jest naturalny w NestJS.
- **Active Record** — encja sama ma metody typu `save()`. W NestJS używa się go rzadziej.

## DataSource i połączenie

`DataSource` to połączenie z bazą plus lista encji, migracji i opcji.

```typescript
import { DataSource } from 'typeorm';
import { User } from './user.entity';
import { Order } from './order.entity';

export const AppDataSource = new DataSource({
  type: 'postgres',
  host: 'localhost',
  port: 5432,
  username: 'app',
  password: 'secret',
  database: 'shop',
  entities: [User, Order],
  migrations: ['src/migrations/*.ts'],
  synchronize: false,
});
```

W NestJS zwykle nie tworzysz `DataSource` ręcznie. Robi to `TypeOrmModule.forRoot()` albo `forRootAsync()`, a serwis dostaje repozytorium przez `@InjectRepository()`.

Ważne opcje:

- `type: 'postgres'` — sterownik bazy,
- `entities` — klasy mapowane na tabele,
- `synchronize` — automatyczne dopasowanie schematu do encji,
- `migrations` — świadome zmiany schematu,
- `logging` — podgląd SQL, przydatny lokalnie.

`synchronize: true` jest wygodne przy pierwszym lokalnym prototypie. Na produkcji schemat zmieniasz migracjami.

## Encja

Encja to klasa z dekoratorami. TypeORM na jej podstawie wie, jak wygląda tabela.

```typescript
import { Column, CreateDateColumn, Entity, OneToMany, PrimaryGeneratedColumn } from 'typeorm';
import { Order } from './order.entity';

@Entity('users')
export class User {
  @PrimaryGeneratedColumn('identity', { type: 'bigint' })
  id: string;

  @Column({ unique: true })
  email: string;

  @Column()
  name: string;

  @CreateDateColumn({ type: 'timestamptz' })
  createdAt: Date;

  @OneToMany(() => Order, (order) => order.user)
  orders: Order[];
}
```

Najczęstsze dekoratory:

- `@Entity('users')` — nazwa tabeli,
- `@PrimaryGeneratedColumn()` — klucz główny z automatycznym numerem,
- `@Column()` — zwykła kolumna,
- `@CreateDateColumn()` / `@UpdateDateColumn()` — daty ustawiane przy zapisie,
- `@Index()` — indeks,
- `@Unique()` — unikalność,
- `@DeleteDateColumn()` — miękkie usuwanie.

`bigint` w JavaScript bywa zwracany jako string, bo `number` nie zawsze pomieści dużą wartość. W API często i tak wysyłasz `id` jako string albo używasz `number`, gdy zakres jest bezpieczny.

Do pieniędzy w encji ustawiasz `numeric`:

```typescript
@Column({ type: 'numeric', precision: 12, scale: 2 })
price: string;
```

Sterownik Postgresa często oddaje `numeric` jako string, żeby nie zgubić precyzji. W serwisie liczysz ostrożnie albo mapujesz wartość świadomie.

## Relacje

Relacje w TypeORM odpowiadają relacjom z [postgres.md](./postgres.md).

### 1:N — użytkownik i zamówienia

Strona z kluczem obcym to strona właściciela relacji. Tu jest nią `Order`.

```typescript
import { Column, Entity, JoinColumn, ManyToOne, OneToMany, PrimaryGeneratedColumn } from 'typeorm';
import { OrderItem } from './order-item.entity';
import { User } from './user.entity';

@Entity('orders')
export class Order {
  @PrimaryGeneratedColumn('identity', { type: 'bigint' })
  id: string;

  @Column({ name: 'user_id', type: 'bigint' })
  userId: string;

  @ManyToOne(() => User, (user) => user.orders, { nullable: false })
  @JoinColumn({ name: 'user_id' })
  user: User;

  @Column({ default: 'new' })
  status: 'new' | 'paid' | 'cancelled';

  @Column({ type: 'numeric', precision: 12, scale: 2 })
  total: string;

  @OneToMany(() => OrderItem, (item) => item.order, { cascade: true })
  items: OrderItem[];
}
```

`@ManyToOne` tworzy klucz obcy. `@OneToMany` jest stroną odwrotną i samo z siebie nie dodaje kolumny.

`userId` obok `user` przydaje się w filtrach i DTO. Relacja `user` przydaje się, gdy chcesz dociągnąć dane użytkownika.

### N:M — tabela pośrednia

Gdy obie strony mają wiele powiązań, TypeORM może utworzyć tabelę łączącą przez `@JoinTable()`.

```typescript
import { Entity, JoinTable, ManyToMany, PrimaryGeneratedColumn, Column } from 'typeorm';
import { Role } from './role.entity';

@Entity('users')
export class User {
  @PrimaryGeneratedColumn('identity', { type: 'bigint' })
  id: string;

  @Column({ unique: true })
  email: string;

  @ManyToMany(() => Role)
  @JoinTable({ name: 'user_roles' })
  roles: Role[];
}
```

Jeśli tabela pośrednia ma własne pola, np. datę nadania roli, lepiej zrobić z niej osobną encję: `UserRole`.

### 1:1

Jedna strona ma `@OneToOne` i `@JoinColumn()`, druga ma samo `@OneToOne`. Klucz obcy siedzi po stronie z `@JoinColumn()`.

## Repozytorium

Repozytorium to zestaw metod do pracy na jednej encji.

```typescript
const user = usersRepository.create({
  email: 'kamil@example.com',
  name: 'Kamil',
});
await usersRepository.save(user);

const found = await usersRepository.findOneBy({ email: 'kamil@example.com' });
const list = await usersRepository.find({
  where: { name: 'Kamil' },
  order: { createdAt: 'DESC' },
  take: 20,
  skip: 0,
});

await usersRepository.update({ id: '1' }, { name: 'Kamil K.' });
await usersRepository.delete({ id: '1' });
```

Różnica między `create` i `save`:

- `create()` składa obiekt w pamięci,
- `save()` robi `INSERT` albo `UPDATE`.

`findOneBy()` zwraca encję albo `null`. W serwisie NestJS zwykle zamieniasz `null` na `NotFoundException`.

Do ładowania relacji używasz `relations` albo QueryBuildera:

```typescript
const order = await ordersRepository.findOne({
  where: { id: '10' },
  relations: { items: { product: true }, user: true },
});
```

To jest odpowiednik `JOIN`. Bez `relations` dostajesz samo zamówienie, bez pozycji i bez użytkownika.

## QueryBuilder

QueryBuilder przydaje się przy filtrach, sortowaniu, paginacji i złożonych złączeniach.

```typescript
const orders = await ordersRepository
  .createQueryBuilder('order')
  .leftJoinAndSelect('order.items', 'item')
  .leftJoinAndSelect('item.product', 'product')
  .where('order.userId = :userId', { userId })
  .andWhere('order.status = :status', { status: 'paid' })
  .orderBy('order.createdAt', 'DESC')
  .take(20)
  .skip(0)
  .getMany();
```

Parametry zapisujesz jako `:userId`, a wartości przekazujesz w obiekcie. TypeORM wstawia je bezpiecznie. Sklejanie SQL ze stringów otwiera drogę do SQL injection.

`leftJoinAndSelect` dociąga relację i mapuje ją na encję. Samo `leftJoin` przydaje się, gdy relacja jest potrzebna tylko w `WHERE`.

## Problem N+1

N+1 pojawia się, gdy najpierw pobierasz listę, a potem w pętli dopytujesz o relację każdego rekordu.

```typescript
const orders = await ordersRepository.find();

for (const order of orders) {
  order.user = await usersRepository.findOneBy({ id: order.userId });
}
```

Przy 50 zamówieniach robi się 1 + 50 zapytań. Lepiej:

```typescript
const orders = await ordersRepository.find({
  relations: { user: true },
});
```

Albo QueryBuilder z `leftJoinAndSelect`. Na rozmowie warto umieć nazwać ten problem i pokazać jedno zapytanie zamiast pętli.

## Lazy, eager i cascade

**Eager** ładuje relację zawsze, przy każdym odczycie encji. Jest wygodne i łatwo nim pobrać za dużo danych.

**Lazy** dociąga relację dopiero przy odczycie pola. Wymaga `Promise` i łatwo prowadzi do N+1.

W API zwykle ładujesz relacje jawnie: `relations` albo QueryBuilder. Wtedy endpoint listy nie ciągnie całego grafu, a endpoint szczegółów ciągnie to, czego potrzebuje.

**Cascade** pozwala zapisać powiązane encje razem z rodzicem:

```typescript
@OneToMany(() => OrderItem, (item) => item.order, { cascade: true })
items: OrderItem[];
```

`cascade: true` przy `save()` zapisze też pozycje. `onDelete: 'CASCADE'` w bazie usuwa pozycje razem z zamówieniem. To dwa różne mechanizmy: jeden działa w TypeORM przy zapisie obiektu, drugi w Postgresie przy `DELETE`.

## Transakcje

Kilka powiązanych zapisów zamykasz w transakcji. Albo zapisze się całość, albo nic.

```typescript
await dataSource.transaction(async (manager) => {
  const order = manager.create(Order, {
    userId,
    status: 'new',
    total: '0.00',
  });
  await manager.save(order);

  const items = payload.items.map((item) =>
    manager.create(OrderItem, {
      order,
      productId: item.productId,
      quantity: item.quantity,
      unitPrice: item.unitPrice,
    }),
  );
  await manager.save(items);
});
```

Wewnątrz transakcji używasz `manager`, a nie zwykłego repozytorium z zewnątrz. Inaczej część zapytań pójdzie poza transakcją.

W NestJS `DataSource` wstrzykujesz do serwisu i wywołujesz `this.dataSource.transaction(...)`.

## Migracje

Migracja to plik z metodami `up` i `down`. `up` wprowadza zmianę, `down` ją cofa.

```typescript
import { MigrationInterface, QueryRunner, Table } from 'typeorm';

export class CreateUsers1735470000000 implements MigrationInterface {
  async up(queryRunner: QueryRunner) {
    await queryRunner.createTable(
      new Table({
        name: 'users',
        columns: [
          { name: 'id', type: 'bigint', isPrimary: true, isGenerated: true, generationStrategy: 'identity' },
          { name: 'email', type: 'text', isUnique: true },
          { name: 'name', type: 'text' },
          { name: 'created_at', type: 'timestamptz', default: 'NOW()' },
        ],
      }),
    );
  }

  async down(queryRunner: QueryRunner) {
    await queryRunner.dropTable('users');
  }
}
```

Typowy cykl:

1. zmieniasz encję,
2. generujesz albo piszesz migrację,
3. sprawdzasz SQL,
4. uruchamiasz migrację na lokalnej bazie,
5. dopiero potem wdrażasz.

TypeORM zapisuje wykonane migracje w tabeli `migrations`. Dzięki temu ta sama zmiana nie wchodzi drugi raz.

`synchronize: true` porównuje encje z bazą i sam zmienia schemat. Przy zmianie nazwy kolumny potrafi uznać starą kolumnę za usuniętą i utworzyć nową. Dane wtedy giną.

## Integracja z NestJS

W module głównym konfigurujesz połączenie. W module funkcji rejestrujesz encje.

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { OrdersModule } from './orders/orders.module';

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
        migrations: ['dist/migrations/*.js'],
      }),
    }),
    OrdersModule,
  ],
})
export class AppModule {}
```

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { Order } from './order.entity';
import { OrdersService } from './orders.service';
import { OrdersController } from './orders.controller';

@Module({
  imports: [TypeOrmModule.forFeature([Order])],
  providers: [OrdersService],
  controllers: [OrdersController],
})
export class OrdersModule {}
```

```typescript
import { Injectable, NotFoundException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Order } from './order.entity';

@Injectable()
export class OrdersService {
  constructor(
    @InjectRepository(Order)
    private readonly ordersRepository: Repository<Order>,
  ) {}

  async findOne(id: string) {
    const order = await this.ordersRepository.findOne({
      where: { id },
      relations: { items: true },
    });
    if (!order) throw new NotFoundException('Order not found');
    return order;
  }
}
```

`forFeature([Order])` rejestruje repozytorium `Order`. `@InjectRepository(Order)` wstrzykuje je do serwisu. `autoLoadEntities: true` zbiera encje z `forFeature`, więc nie musisz ich drugi raz wypisywać w `forRoot`.

## Przykład: lista zamówień z paginacją

To typowy endpoint panelu: filtr, sortowanie i strona wyników.

```typescript
async findMany(query: { userId?: string; status?: string; page: number; limit: number }) {
  const qb = this.ordersRepository
    .createQueryBuilder('order')
    .leftJoinAndSelect('order.user', 'user')
    .orderBy('order.createdAt', 'DESC')
    .take(query.limit)
    .skip((query.page - 1) * query.limit);

  if (query.userId) qb.andWhere('order.userId = :userId', { userId: query.userId });
  if (query.status) qb.andWhere('order.status = :status', { status: query.status });

  const [items, total] = await qb.getManyAndCount();
  return { items, total, page: query.page, limit: query.limit };
}
```

`getManyAndCount()` zwraca stronę i łączną liczbę rekordów. Frontend może wtedy zbudować paginację.

Przy dużych tabelach `skip` robi się wolny, tak jak `OFFSET` w SQL. Wtedy paginujesz po `createdAt` i `id` ostatniego rekordu.

## Najczęstsze błędy

1. `synchronize: true` na produkcji.
2. Ładowanie relacji w pętli — N+1.
3. `eager: true` na dużych relacjach — każdy odczyt ciągnie za dużo danych.
4. Brak transakcji przy zapisie zamówienia i pozycji.
5. Użycie zwykłego repozytorium wewnątrz `dataSource.transaction()` zamiast `manager`.
6. Sklejanie warunków QueryBuildera ze stringów.
7. Zwracanie encji z hasłem albo tokenem refresh prosto z kontrolera.
8. Traktowanie `numeric` jak zwykłego `number` bez sprawdzenia typu.
9. Brak indeksu na kolumnie relacji, np. `user_id`.
10. Mieszanie logiki HTTP z zapytaniami: kontroler powinien wołać serwis, a serwis repozytorium.

## Ściąga pod rozmowę

**Czym jest TypeORM?**  
ORM, który mapuje klasy TypeScript na tabele. Encja opisuje tabelę, repozytorium obsługuje odczyt i zapis.

**Data Mapper czy Active Record?**  
W NestJS zwykle Data Mapper: encja jest modelem danych, a repozytorium wykonuje operacje.

**Po co migracje?**  
Żeby schemat bazy zmieniał się świadomie i powtarzalnie. `synchronize` jest wygodne lokalnie i ryzykowne na produkcji.

**Jak załadować relacje?**  
Przez `relations` w `find` albo `leftJoinAndSelect` w QueryBuilderze. Relacje ładujesz jawnie, pod konkretny endpoint.

**Czym jest N+1 w TypeORM?**  
Pętlą, która dla każdego rekordu robi osobne zapytanie o relację. Rozwiązanie: jedno zapytanie z `JOIN`.

**Jak zrobić transakcję?**  
`dataSource.transaction(async (manager) => { ... })` i wszystkie zapisy przez `manager`.

**Kiedy QueryBuilder, a kiedy `find`?**  
`find` wystarcza przy prostym CRUD. QueryBuilder przy filtrach dynamicznych, złożonych złączeniach i `getManyAndCount`.

**Czy TypeORM chroni przed SQL injection?**  
Tak, gdy używasz parametrów i metod repozytorium. Sklejanie SQL ze stringów tę ochronę omija.

**Po co `userId` obok relacji `user`?**  
`userId` jest wygodne w filtrach i zapisie. Relacja `user` służy do dociągnięcia danych powiązanego rekordu.

**Co zwraca `findOneBy`, gdy nic nie znajdzie?**  
`null`. W NestJS serwis albo kontroler zamienia to na `404`.

## Minimum do zapamiętania

TypeORM mapuje encje na tabele i pozwala pracować na repozytoriach. Relacje opisujesz dekoratorami, a ładujesz je jawnie. Migracje zmieniają schemat, transakcje spinają kilka zapisów, a QueryBuilder obsługuje trudniejsze listy.

Jeśli umiesz napisać encje `User` i `Order`, wstrzyknąć repozytorium w NestJS, dociągnąć relacje bez N+1 i zapisać zamówienie w transakcji, masz solidną bazę pod rozmowę przy poziomie dobrym.
