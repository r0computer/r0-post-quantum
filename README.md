# @r0computer/post-quantum

Post-quantum cryptography in plain, auditable JavaScript, with no native code: ML-KEM (FIPS 203) key encapsulation,
ML-DSA (FIPS 204) and SLH-DSA (FIPS 205) signatures, Falcon, and hybrid KEMs such as X-Wing (X25519 + ML-KEM-768).

r0 uses it to encrypt messages to sealed servers with hybrid post-quantum encryption and to sign its records.

## Install

```sh
npm install @r0computer/post-quantum
```

## Quick start

```js
import { ml_kem768 } from '@r0computer/post-quantum/ml-kem.js';
import { ml_dsa65 } from '@r0computer/post-quantum/ml-dsa.js';

const { publicKey, secretKey } = ml_kem768.keygen();
const { cipherText, sharedSecret } = ml_kem768.encapsulate(publicKey);
const same = ml_kem768.decapsulate(cipherText, secretKey); // equals sharedSecret

const keys = ml_dsa65.keygen();
const msg = new TextEncoder().encode('hello');
const sig = ml_dsa65.sign(msg, keys.secretKey);
console.log(ml_dsa65.verify(sig, msg, keys.publicKey)); // true
```

## API

- `ml-kem.js`: `ml_kem512`, `ml_kem768`, `ml_kem1024` with `keygen`, `encapsulate`, `decapsulate`.
- `ml-dsa.js`: `ml_dsa44`, `ml_dsa65`, `ml_dsa87` with `keygen`, `sign`, `verify`.
- `slh-dsa.js`: the SLH-DSA parameter sets; `falcon.js`: Falcon.
- `hybrid.js`: hybrid KEMs, including `ml_kem768_x25519` (X-Wing).
- `utils.js`: random bytes and helpers. Source TypeScript is included under `src/`.

## Security notes

- Use hybrid KEMs (classical + post-quantum) unless you have a reason not to.
- JavaScript cannot guarantee constant-time execution; keep secret keys on devices you control.

## Licence

MIT (see LICENSE). Repackaged by r0, 2026; the code and its copyright notices are unchanged.
