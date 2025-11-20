# Class `TEnvironment`

The `TEnvironment` class provides static utility methods for environment initialization, random number generation, and test error message handling.

---

## Methods

### 👉 **InitEnvironment**  
`static BOOL InitEnvironment(void)`  
  Initializes the environment.  
  *Return value:* `TRUE` if initialization succeeds, otherwise `FALSE`.

### 👉 **CloseEnvironment**  
`static void CloseEnvironment(void)`  
Releases resources and closes the environment.

---

### 👉 **GenerateRandomUINT32**  
`static UINT32 GenerateRandomUINT32(void)`  
Generates a random 32‑bit unsigned integer.

---

### 👉 **GenerateRandomUINT64**  
`static UINT64 GenerateRandomUINT64(void)` 
Generates a random 64‑bit unsigned integer.

### **`static DOUBLE GenerateRandomDOUBLE(DOUBLE iMin, DOUBLE iMax)`**  
  Generates a random floating‑point number within the range `[iMin, iMax]`.  
  *Default values:* `iMin = 0`, `iMax = 1`.

---

### **`static BOOL ShowTestErrorMessages(INT32 iErrorCode, CONST_PCHAR iErrorMessage, ...)`**  
  Displays a formatted error message with an error code and description.  
  Supports variable arguments (`...`) for extended formatting.  
  *Return value:* `TRUE` if the message is successfully displayed, otherwise `FALSE`.
