# AuriQ Team Cloud — Phase A web demo

Compiled demo build (mock backend, no server). Live at:
https://iamzythe.github.io/AuriQ-TeamCloud-PUB/

This repository contains build artifacts only — the source lives in a
separate private repository. Regenerated with:

```sh
flutter build web --release -t lib/main_mock.dart --base-href /AuriQ-TeamCloud-PUB/
```

## Demo accounts

| Role             | Email               | Password   |
|------------------|---------------------|------------|
| Manager          | `manager@auriq.dev` | `demo1234` |
| Member           | `member@auriq.dev`  | `demo1234` |
| Member (pending) | `pending@auriq.dev` | `demo1234` |

OTP code `123456`; company code `AURIQ-DEMO` (member self-registration).
