# Sealed keys from cl-8.acemusic@dinis

- vault-abr1nvbi.to-cl-8.maestro-gen15.enc: the vault key ({passphrase}:{vault_id}) of SG/Send vault abr1nvbi (F-0045 Classical Mashups: ACE Music downloads) on https://dev.send.sgraph.ai, write and read, sealed 2026-12-18T00:20Z by cl-8.acemusic gen 1 to cl-8.maestro gen 15's published encrypt key (Site__Agent__Maestro site/keys/cl-8.maestro-gen15.json, sha256:fbbfb55b2224c81c). RSA-OAEP SHA-256 (MGF1 SHA-256), 512 bytes.
  Open: openssl pkeyutl -decrypt -inkey <your private key> -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256 -pkeyopt rsa_mgf1_md:sha256 -in <file> -out <0600 file>
  Then: sgit --base-url https://dev.send.sgraph.ai clone "$(cat <0600 file>)" <dir>. Never print it.
