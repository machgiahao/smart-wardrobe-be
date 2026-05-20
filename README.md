## Commit Naming Convention

```txt
feat(<scope>): dùng khi thêm feature, API, business logic hoặc module mới
fix(<scope>): dùng khi sửa bug, validation, runtime error hoặc security issue
refactor(<scope>): dùng khi cải thiện structure hoặc tối ưu code mà không đổi business logic
chore(<scope>): dùng khi setup config, dependency, tooling, docker, prisma hoặc infrastructure
docs(<scope>): dùng khi cập nhật README, tài liệu hoặc hướng dẫn setup
style(<scope>): dùng khi format code, rename variable hoặc fix lint mà không đổi logic
test(<scope>): dùng khi thêm hoặc cập nhật unit test/integration test
build(<scope>): dùng khi chỉnh build system, Docker hoặc production configuration
ci(<scope>): dùng khi setup hoặc cập nhật CI/CD workflow
```

## 1. Define model schema

- Tạo model mới trong thư mục `prisma/schema`.

- Chạy lệnh `pnpm run prisma:generate` để generate Prisma client.

- Chạy lệnh `pnpm run prisma:migrate:dev --name <đặt tên migration>` để sync thay đổi vào trong database, câu lệnh migration tương ứng được sinh ra ở thư mục `prisma/migrations`.