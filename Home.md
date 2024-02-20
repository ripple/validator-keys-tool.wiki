Welcome to the validator-keys-tool wiki!

### Explanation of https://github.com/ripple/validator-keys-tool/blob/master/src/ValidatorKeys.cpp#L219-L251

1. Check that the manifest isn't revoked, or won't be revoked when the sequence is incremented.
1. Increment the sequence, indicating this is the newest, most valid manifest.
1. Generate a random key pair for the token / signing key.
1. Create a serializable object that will represent the manifest, and populate the fields (sequence, public key, signing public key, and optional domain).
1. Sign the manifest with both the signing key, and the master key.
1. Serialize the manifest so it can be exported, and store it in `manifest_`.
1. Encode the manifest as base64, and return it along with the signing secret key.