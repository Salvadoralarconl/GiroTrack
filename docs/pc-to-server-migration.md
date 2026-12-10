# Moving GiroTrack from the PC to the server

## Scope

Move the existing workspace, not just the source code. This plan keeps the current Node.js and Cloudflare local-emulator architecture on an internal server. Moving to hosted Cloudflare D1/R2 would be a separate migration.

No data is moved by this document. The current PC remains the working installation until the cutover is approved.

## What must travel together

- The entire active state directory: `.wrangler/state` by default, or the directory configured by `GIROTRACK_LOCAL_STATE`. It contains the local D1 database, R2 attachments, and related runtime state. Copying only a database file misses uploaded PDFs and other files.
- The active secrets file: `.dev.vars` by default, or `GIROTRACK_SECRETS_FILE`. Preserve every versioned vault key, not just the newest key. The server can relocate this file to its protected secrets directory.
- The exact application commit, `pnpm-lock.yaml`, and the DB/BUCKET binding names and stable database identifier from `wrangler.local.json`. Use the same dependency versions for the initial restore; upgrade later.
- A manifest recording the Git commit, Node version, backup timestamp, source state location, and a checksum/file list. Do not put secret values in the manifest.

The database includes vendor records, payment profiles and vendor defaults, invoice profile snapshots, schedules, invoice/payment history, ignored/deleted occurrences, payment requests and approvals, account password hashes, notification settings, and activity attribution. Signature records and document blobs also need the full state directory. Encryption keys are needed for saved portal credentials and authenticator recovery.

GitHub and Excel reports are not backups of this workspace. Local business data and keys must stay out of the repository.

## Proposed easy workflow

Add two local administrative commands as a follow-up:

1. **Create migration backup**: require GiroTrack to be stopped, collect the state directory and the secrets file into one restricted backup directory, write a manifest/checksums, and verify the copied files. Do not create or rotate keys. Do not print passwords, keys, or account data to logs.
2. **Restore migration backup**: verify checksums and the expected application version, refuse to overwrite an existing workspace by default, and restore into a new empty destination. Require an explicit destination and administrator confirmation before replacing data. Preserve the source backup unchanged.

Do not expose a downloadable backup containing keys to ordinary workspace users. A portable package holds both encrypted records and their decryption keys. Store it on an access-controlled, encrypted company drive, and transfer it through an approved private channel.

The existing backup procedure in `girosol-server-setup.md` can be used now. The commands above are a proposed improvement, not implemented yet.

## Rehearsal before cutover

1. Record the actual active state and secrets paths. Record the current commit and dependency versions.
2. Stop GiroTrack so SQLite/WAL files and attachments are copied consistently. Take the complete paired backup, verify it, then restart the PC installation for normal work.
3. Prepare the server from the same commit and frozen lockfile. Keep its data and secrets outside the replaceable application source folder. Restrict their permissions to the service account and administrators.
4. Restore the rehearsal backup to a separate empty location. Point `GIROTRACK_LOCAL_STATE` and `GIROTRACK_SECRETS_FILE` at that restored copy. Keep the stable DB/BUCKET configuration. Do not generate a fresh vault key or seed a replacement workspace.
5. Build and start the server privately. Users sign in again on the server hostname; do not expect browser sessions from the PC to transfer.
6. Compare vendor, payment-profile, invoice, schedule, user, activity, and payment-request counts. Spot-check vendor defaults and invoice account overrides. Open several PDFs, signatures and approved requests. Run `node scripts/vault-keys.mjs status` with the restored secrets path to verify encrypted records can still open. Test sign-in and authenticator recovery using authorized test accounts.
7. Do not use the rehearsal server for real changes. Continue normal work on the PC until the final cutover.

## Final cutover and rollback

1. Announce a short write freeze. Stop GiroTrack on the PC.
2. Create and verify a fresh full backup. Restore it to the prepared server before anyone starts making changes there.
3. Start the server, repeat the checks, then direct users to its HTTPS URL. Keep the PC instance stopped to avoid two diverging workspaces.
4. Keep the PC backup and previous app version for rollback. If validation fails before server writes begin, stop the server and restart the unchanged PC installation. If server writes have begun, reconcile or back up those changes before rollback; do not silently discard them.
5. Schedule regular protected backups of server state and secrets together, with a restore rehearsal. Retain a separate protected copy off the server.

See [server setup](girosol-server-setup.md) for service, reverse proxy, HTTPS, secret-file permissions, backup, and key-rotation details.
