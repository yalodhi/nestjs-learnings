# 🚀 NestJS Learning Guide  

This repository contains my learning notes and examples while exploring **NestJS**.  
NestJS is a progressive Node.js framework for building efficient, scalable, and maintainable server-side applications.  

## 📂 Project Structure   

nestjs-learning/
│── src/
│   ├── app.module.ts
│   ├── main.ts
│   ├── users/
│   │   ├── users.module.ts
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   ├── dto/
│   │   │   └── create-user.dto.ts
│   │   └── entities/
│   │       └── user.entity.ts
│
│── middleware/
│   └── logger.middleware.ts
│
├── package.json
└── README.md

# Modules
Modules are the building blocks of a NestJS application.

@Module({
  imports: [],
  controllers: [UsersController],
  providers: [UsersService],
})
export class UsersModule {}

# Controllers
Controllers handle routes and requests.

@Controller('users')
export class UsersController {
  @Get()
  findAll() {
    return 'Return all users';
  }
}

# Providers (Services)
Providers (usually Services) handle business logic.

@Injectable()
export class UsersService {
  private users = [];
  findAll() {
    return this.users;
  }
}

# REST API CRUD Example

@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Get()
  findAll() {
    return this.usersService.findAll();
  }

  @Post()
  create(@Body() user: any) {
    return this.usersService.create(user);
  }

  @Put(':id')
  update(@Param('id') id: string, @Body() user: any) {
    return this.usersService.update(+id, user);
  }

  @Delete(':id')
  remove(@Param('id') id: string) {
    return this.usersService.remove(+id);
  }
}

# Middleware
Middleware executes before route handlers.

@Injectable()
export class LoggerMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    console.log(`[Request] ${req.method} ${req.url}`);
    next();
  }
}

Apply it in app.module.ts:

export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer.apply(LoggerMiddleware).forRoutes('*');
  }
}

# Pipes & Validation
DTO (Data Transfer Object) with validation:

import { IsString, IsInt } from 'class-validator';
export class CreateUserDto {
  @IsString()
  name: string;

  @IsInt()
  age: number;
}
Apply globally in main.ts:

app.useGlobalPipes(new ValidationPipe());

# Exceptions
@Get(':id')
findOne(@Param('id') id: string) {
  if (id !== '1') {
    throw new NotFoundException('User not found');
  }
  return { id, name: 'John Doe' };
}

## Installation & Running
# Install dependencies
npm install

# Start the application
npm run start:dev
Server will run at: http://localhost:3000






