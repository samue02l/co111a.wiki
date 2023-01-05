## RISC-V 處理器
* RISC-V是指令集，RISC全名是（Reduced Instruction set computer）,是屬於cpu指令集架構的架構之一
* 念作'risk-five'。是一個簡單的指令集電腦
> RISC-V的特點：
* 穩定
* 可以把一個系統區分成一小塊來做分析

> RISC-V的優點：
* 架構簡單
* 成本很低
* 電晶體的面積越小，功能消耗越少

## RISC-V 處理器的架構
* 暫存器都有自己的ABI Name，例如 x0 的別名為 Zero
* 內含 32 個整數暫存器 (x0-x31)
*  RISC-V 的 PC 不屬於 x0-x31，是一個獨立的暫存器
>浮點運算單元
* 多出 32 個浮點暫存器 (f0-f31)

>常見的ISA
* X86
* ARM
* RISC-V

## RISC-V 指令集
* RV32I：基礎整數指令集（固定不變）
* RV32M：乘法和除法
* RV32F：單精度浮點操作（和 RV32D:雙精度浮點操作）
* RV32A：原子操作
* RV32C：可選的壓缩擴展 (對應 32 位元的 RV32G)
* RV32B：基本擴展
* RV32V：向量擴展（SIMD）指令
* RV32G:是RV32IMAFD的簡稱，常見的指令集，擁有整數、乘除、原子、浮點 (單精+雙精)的組合
* RV64G：RISC-V 的 64 位地址版本

`含乘除法的指令集 example:(RV32IM = RV32I + RV32M)`

## RISC-V 中斷與異常
### CSR 暫存器
全名是（Control and status registers) 
* 記錄處理器的狀況

### 壓縮指令集
* RISC-V有16, 32, 48, 64 等格式的指令