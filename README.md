## 1. Define model schema

- Tạo model mới trong thư mục `prisma/schema`.

- Chạy lệnh `pnpm run prisma:generate` để generate Prisma client.

- Chạy lệnh `pnpm run prisma:migrate:dev --name <đặt tên migration>` để sync thay đổi vào trong database, câu lệnh migration tương ứng được sinh ra ở thư mục `prisma/migrations`.