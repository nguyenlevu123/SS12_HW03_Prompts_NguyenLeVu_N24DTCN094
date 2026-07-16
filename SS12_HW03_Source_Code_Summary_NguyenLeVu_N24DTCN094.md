# SS12_HW03_Source_Code_Summary_NguyenLeVu_N24DTCN094

File này tổng hợp mô tả source code đã sinh.

## Project ZIP

Dự án Spring Boot đầy đủ nằm trong file:

`SS12_HW03_eKYC_SpringBoot_Project_NguyenLeVu_N24DTCN094.zip`

## Thành phần chính

- Entity: `AccountRegistration`
- DTO Request: `AccountRegistrationRequest`
- DTO Response: `AccountRegistrationResponse`
- Repository: `AccountRegistrationRepository`
- Service Interface: `AccountRegistrationService`
- Service Implementation: `AccountRegistrationServiceImpl`
- Controller: `AccountRegistrationController`
- Custom Validation:
  - `ValidCitizenId`
  - `CitizenIdValidator`
- Exception:
  - `DuplicateRegistrationException`
  - `GlobalExceptionHandler`
  - `ErrorResponse`
- Mermaid Architecture Diagram: nằm trong `README.md`

## API

```http
POST /api/v1/accounts/register
```
