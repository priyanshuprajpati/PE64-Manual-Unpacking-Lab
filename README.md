# 🔓 Manual Unpacking of x64 UPX Binary

In real-world malware analysis and reverse engineering, automatic unpackers like `upx -d` often fail because binaries are modified or wrapped in custom layers. In this walkthrough, I manually unpacked a **64-bit Windows executable (`packed.exe`)** from memory, rebuilt its broken imports, and patched the PE header so it runs cleanly on disk.

---

## 🛠️ Tools I Used

* **Detect It Easy (DIE v4.1.0):** Used for initial triage (checking packer signatures, section entropy) and later for patching the PE header flags.
* **x64dbg:** Used for dynamic analysis, setting hardware breakpoints on the stack, and tracing execution down to the Original Entry Point (OEP).
* **Scylla (x64):** Used to dump the unpacked memory image and reconstruct the Import Address Table (IAT).

---

![Step 1](1%20png.png)

### Step 1: Reaching the Entry Point & Setting Up the ESP Trick
I started by loading `packed.exe` into **x64dbg** and hitting `Run` (`F9`) to land at the packer's Entry Point (`0x00007FF61FD8A520`). 

Right at the top, you can see `push rbx`, `push rsi`, `push rdi`, and `push rbp`. Before UPX begins unpacking the real code, it saves the original CPU register values onto the stack (`RSP`) so it can restore them later. After stepping past these `push` instructions to `lea rsi` (`0x00007FF61FD8A524`), I placed a **Hardware Read Breakpoint** (`bphws rsp, r, 1`) on `RSP`. This way, I don't have to manually step through thousands of decompression loop iterations—the debugger will automatically pause the exact moment UPX finishes unpacking and tries to read those saved registers back.

---

![Step 2](2png.png)

### Step 2: Catching the Tail Jump (`JMP`) to OEP
After resuming execution (`F9`), the unpacking loop ran in the background and my hardware breakpoint triggered right at the `pop` instructions where UPX restores the registers.

Just a few lines below at `0x00007FF61FD8A760`, I spotted the **Tail Jump**: `jmp packed.7FF61FD81F00` (followed by empty `0000` padding). This jump takes execution out of the `UPX1` packer section and lands directly on the program's **Original Entry Point (`0x00007FF61FD81F00`)**. Once inside the unpacked code, I attached **Scylla**, ran `IAT Autosearch` -> `Get Imports` (cleaned up 3 invalid entries), and used `Dump` + `Fix Dump` to save the binary as `packed_dump_SCY.exe`.

---

![Step 3](3%20png.png)

### Step 3: Checking the Rebuilt Binary & Troubleshooting ASLR
Opening `packed_dump_SCY.exe` back in **Detect It Easy (DIE)** confirmed that the UPX signature was completely gone and the original `Microsoft Visual C/C++` compiler signature was back. 

However, when I double-clicked the unpacked executable to test it, the console opened blank and nothing printed. Since I dumped a live 64-bit process from RAM, Scylla saved its runtime relocated `ImageBase` (`0x00007FF61FD80000`). When Windows tried to run it again, **ASLR (`DYNAMIC_BASE`)** shifted the memory addresses a second time, breaking the references. To fix this, I opened `IMAGE_OPTIONAL_HEADER` inside DIE's PE editor.

---

![Step 4](4%20png.png)

### Step 4: Disabling `DYNAMIC_BASE` to Restore Execution
I unchecked `Readonly` mode at the top right, navigated to `DllCharacteristics` (`8160`), and unchecked **`IMAGE_DLLCHARACTERISTICS_DYNAMIC_BASE` (`0x0040`)**, changing the flag value to `8120`.

**Final Result:** With ASLR disabled on the dumped binary, Windows stopped shifting the base address at runtime. Double-clicking `packed_dump_SCY.exe` now runs the program smoothly just like the original, and it is completely ready for static analysis in **Ghidra** or **IDA Pro**.
