

# Examples

The following examples use the AWS CLI to create DK (ZKA) keys and use them with the supported operations. The ARNs are placeholders. The MAC, cipher text, PIN block, and random values are sample outputs and differ each time that you run a command.

**Note**  
You need AWS CLI version 2.44.0 or later. Earlier versions don't include the DK (ZKA) parameters. Your IAM identity also needs permission for `payment-cryptography:CreateKey` and for the data plane actions that you use, such as `GenerateMac`, `VerifyMac`, `EncryptData`, `DecryptData`, `GeneratePinData`, and `TranslatePinData`.

Keep the following in mind as you work through the examples:
+ You don't use a DK (ZKA) key directly. Each operation derives a session key from the DK (ZKA) key and a 32-character hexadecimal `RandomValue`.
+ If you omit `RandomValue` when you generate a MAC, encrypt data, or translate a PIN block to a DK (ZKA) key, AWS Payment Cryptography creates one and returns it. You must pass the same value to the matching verify, decrypt, or translate-from-ZKA request.
+ The `--mac-length` parameter counts hexadecimal characters. A value of 8 produces a 4-byte MAC.