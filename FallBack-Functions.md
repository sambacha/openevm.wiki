FALLBACK FUNCTIONS

```kotlin
  /**
   * Code to detect:
   *
   *  PUSH1 0x04
   *  CALLDATASIZE
   *  LT
   *  PUSH3 0x000239   (where this could be PUSH1, PUSH2, or PUSH3)
   *  JUMPI
   *
   */

// Detect PUSH1 0x04


  /**
   * Code to detect:
   *
   *  CALLDATASIZE
   *  ISZERO
   *  PUSH2 0x02a3  (where this could be PUSH1, PUSH2, or PUSH3)
   *  JUMPI
   *
   */