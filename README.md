# PIS Faculty Management System V3

This is the V3 operational package.

## Main Fix

This version removes the form-token blocker that caused:

```text
Security token expired
```

Add Teacher, Register Teacher, Edit Teacher, Add Schedule, and Save Settings should now submit normally.

## Run

1. Extract the ZIP.
2. Open the folder `pis-fms-operational-v3` in VS Code.
3. Copy `.env.example` and rename the copy to `.env`.
4. Run:

```bash
npm install
npm start
```

5. Open:

```text
http://localhost:3000
```

## Login

Admin:

```text
admin@pis.edu.ph
ChangeMeAdmin123!
```

Teacher:

```text
teacher@pis.edu.ph
Teacher123!
```

## Important

This is a full-stack app. It cannot run on GitHub Pages. Use Render, Railway, VPS, or local Node.js.
