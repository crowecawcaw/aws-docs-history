

# ZKA

ZKA (Zentraler Kreditausschuss) is a German banking security scheme for card payments that is based on TDES. AWS Payment Cryptography calls the keys that this scheme uses DK (ZKA) keys. For more information about the scheme, see [Die Deutsche Kreditwirtschaft](https://die-dk.de/) on the die-dk.de website.

**Note**  
ZKA is distinct from the newer German scheme that is required for girocard and for German Banking Industry Committee (GBIC) certification.

ZKA derives a separate session key for each operation from a DK (ZKA) key and a random value that the two parties exchange. AWS Payment Cryptography derives these session keys inside the HSM, so your application never sees the DK (ZKA) key or the session keys.