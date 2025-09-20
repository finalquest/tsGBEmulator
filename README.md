# tsGBEmulator

## Project Overview
Construir un emulador de **Game Boy (DMG)** con foco en aprendizaje y entregas iterativas. La meta es lanzar una **v0.1** sin PPU/APU (CPU + MMU + pruebas + harness web), avanzar a **v0.2** con el background del PPU y seguir extendiendo capacidades gradualmente. Se prioriza simplicidad, automatización de pruebas y tooling de depuración.

## Scope
### Incluido (serie v0.x)
- CPU LR35902 con ejecución por instrucción y conteo de ciclos.
- MMU con mapa de memoria DMG y soporte para cartuchos **MBC0** y **MBC1**.
- Interrupciones (IME, IE/IF, EI/DI), HALT/STOP.
- Timers (DIV, TIMA, TMA, TAC).
- PPU por fases (OAM Search → Pixel Transfer → HBlank → VBlank) evolutivo: primero background, luego window y sprites.
- Joypad (P1) básico.
- DMA OAM (`0xFF46`) con bloqueo de accesos a OAM durante la copia.
- Harness web con panel de registros, consola serial, Run/Step/Pause y breakpoints.
- Validación con test ROMs vía salida Serial.

### Excluido por ahora
- Audio/APU.
- Game Boy Color (CGB) y Super Game Boy (SGB).
- MBC3 RTC, MBC5.

## Tech & Tooling
- **Lenguaje**: TypeScript en modo estricto.
- **Frontend**: Vite + Canvas 2D + WebAudio (stub) + DOM para tooling.
- **Testing**: Vitest + fast-check (property-based) con cobertura por opcode.
- **Formato**: ESM, ESLint, Prettier y Husky (pre-commit test/format).
- **Performance target**: ~70K ciclos por frame (≈59.7 FPS) en navegador.

## Directory Layout
```
/src
  /core
    cpu.ts           // registros, flags, fetch-decode-exec, step() -> cycles
    opcodes.ts       // tablas 0x00..0xFF y CB 0x00..0xFF
    alu.ts           // add/sub/adc/sbc/and/or/xor/cp, inc/dec, rot/shift
    mmu.ts           // bus read/write, espejos y regiones IO
    interrupts.ts    // IME, IE/IF, HALT/STOP, despacho
    timer.ts         // DIV/TIMA/TMA/TAC, overflow, interrupción
    ppu.ts           // modos, LY/LYC/STAT/VBlank, render por scanline
    dma.ts           // DMA OAM (0xFF46)
    joypad.ts        // P1 (selección filas / lectura buttons)
    /cart
      cartridge.ts   // interfaz y routing MBC
      mbc0.ts        // ROM only
      mbc1.ts        // ROM/RAM banking, enable RAM, modos 16/8
  /frontend
    ui.ts            // panel registros, consola Serial, controles
    video.ts         // canvas blit del framebuffer (160x144, 4 tonos)
    loader.ts        // drag&drop de ROMs, persistencia RAM (IndexedDB)
  /utils
    bit.ts, assert.ts, logger.ts, tracer.ts
/tests
  cpu/*.test.ts, alu/*.test.ts, mmu/*.test.ts, timer/*.test.ts
```

## Core Contracts
- **CPU**: `step(): number` ejecuta 1 instrucción y retorna los ciclos; estado visible `{ A,B,C,D,E,H,L, F:{Z,N,H,C}, PC, SP }`.
- **MMU/Bus**: `read8(addr: u16): u8`, `write8(addr: u16, val: u8)` y hook opcional `onSerialByte?(b: u8)`.
- **PPU**: `tick(cycles: number)`, `framebuffer: Uint8Array(160*144)` y señalización de `vblank`.
- **Timer**: `tick(cycles: number)` manipula DIV/TIMA/TMA/TAC y genera IRQ de timer.
- **Interrupts**: `service(cpu, mmu): void` cuando `IME=1` y `IF&IE` contiene flags activos.
- **DMA**: `tick(cycles: number)` bloquea lecturas a OAM durante la transferencia.
- **Joypad**: `press/release(button)` y `readP1()` respetando líneas de selección.

### Execution Loop (frontend)
- Iterar `cpu.step()` hasta acumular **70 224 ciclos** por frame de Game Boy.
- Propagar `cycles` a `ppu.tick`, `timer.tick` e `interrupts` en cada paso.
- Tras VBlank, volcar `framebuffer` al canvas.

## Quality & Testing
### Acceptance Targets
- Cada entrega incluye tests automáticos (unitarios o integración) y pasa CI.
- `step()` devuelve ciclos correctos por opcode, incluidas rutas condicionales.
- Cobertura mínima por opcode: **≥90 %** de rutas significativas (flags/timing).
- El harness web permite cargar ROMs, ejecutar Run/Step/Pause, visualizar registros/flags, usar la consola Serial y establecer breakpoints.

### Test Strategy
- Unitarias enfocadas en ALU, LD/JP/JR, operaciones de pila y control.
- Property-based (`fast-check`) para ADD/ADC, SUB/SBC, CP, INC/DEC y rotaciones CB.
- ROMs de diagnóstico por Serial (p.e. `cpu_instrs`) validan CPU sin PPU.
- Integración PPU con demos simples y, más adelante, `dmg-acid2` (cuando haya sprites/window).

---
Para detalles de planificación por sprint e issues, revisá `PLAN.md`.
