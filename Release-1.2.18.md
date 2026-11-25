# VAOS 1.2.18

[Download and release notes](https://github.com/indipranisha/VAOS/releases/tag/v1.2.18) · [Versioned knowledgebase](https://github.com/indipranisha/VAOS/blob/v1.2.18/docs/KNOWLEDGEBASE.md)

This release improves Settings organization, Projects scrolling, encrypted configuration bundles, video review CPU analysis and playback speeds, and training review/status controls.

## Upgrade

Install requirements.txt into your existing virtual environment. Allow active training to finish or stop it safely before restarting VAOS. Refresh browser pages after restart. New page templates can appear before the backend has reloaded: encrypted export returning Method Not Allowed or missing detection boxes indicates that the service may still be running an older version. Check About VAOS for installed versus running versions.

## Encrypted project bundles

Export and import require the same eight-character, case-sensitive ASCII alphanumeric passphrase. The VAOS-SEALED-1 format uses AES-256-GCM, scrypt and base64 encoding. Use a random passphrase and share it separately. Forgotten passphrases cannot be recovered. Imported configuration is stored unencrypted locally. Bundles exclude image data, model weights, credentials and dataset files. Existing saved bundles remain readable; new plaintext uploads are rejected.

See the [bundle guide](https://github.com/indipranisha/VAOS/blob/v1.2.18/docs/PROJECT_BUNDLES.md). Export uses POST with name/passphrase JSON; import uses file/passphrase multipart fields.

## Verification

The release passed 84 API security tests, 8 bundle tests and 8 UI shell checks. Active training weights and host-specific model metadata are excluded from the release commit.

[[Home]] · [[Training-and-review]]
