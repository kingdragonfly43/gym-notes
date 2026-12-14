# A local database is the phone's store; Firestore holds the cloud copy

Two commitments pulled against each other.
[ADR-0002](0002-flutter-and-firebase.md) rested the "never lose two years of
lifts" promise on an anonymous Firebase account from first launch, upgraded at
sign-in with `linkWithCredential()`, and treated Firestore's offline cache as the
phone's copy of the user data. The privacy policy, the store data forms, the
health-data stance and the under-13 rule all rest on **a never-signed-in user's
data never leaving the phone**. An anonymous Firestore client with its network on
uploads every write, so both could not be true. Creating an anonymous account is
also a server call, and the zero-friction first run has to work in a basement gym
with no signal.

We chose **one on-device SQLite database as every installation's store**, signed
in or not, with **Firestore holding a signed-in account's cloud copy**, kept in
step by the app's own code. **There is no Firebase account until sign-in.**

Resolved in [Where a never-signed-in user's data lives](https://github.com/kingdragonfly43/gym-notes/issues/31);
the SDK facts below are from
[the research note](https://github.com/kingdragonfly43/gym-notes/blob/research/firestore-local-data/docs/research/firestore-local-data.md)
on the `research/firestore-local-data` branch.

## Considered options

**Upload anonymous users' data and revise the promises** was ruled out first.
Washington's My Health My Data Act needs consent before collecting possible
health data, so every first launch would open on a consent box, which is the
zero-friction differentiator gone. An under-13 user would have data collected.
Every casual user would spend the project's shared daily quota. And it still
leaves the offline first launch unsolved.

**Firestore's offline cache with the network disabled until sign-in** fails on
the SDK itself. Pending writes are queued per UID: writes made with no Auth user
sit under the empty UID and are never sent under a later user's credentials. An
anonymous UID avoids that only while the UID never changes, and it changes in
the ordinary cases: `linkWithCredential()` fails with `credential-already-in-use`
for a Google or Apple account that already exists, which is exactly the
non-empty-cloud-account sign-in, and every sign-out changes it too. Anonymous
sign-in needs a connection, with no offline mode. The cache holds only what this
phone has read or written and may be incomplete, so it cannot be the only copy
kept after sign-out or exported offline. A Firestore client lead advises a
network-disabled instance only for "a small few documents that are updated
rarely", because the queue grows without bound.

**A local database before sign-in, switched to Firestore's cache after** would
work, but every read path needs two implementations or a layer to hide them, and
sign-out has to copy everything back out of a cache that may be incomplete,
which is the risky half of the problem moved rather than solved.

**A hand-written sync layer** is normally the thing to avoid. It is tractable
here because two earlier decisions removed concurrent writers. **One
installation per account** makes the phone the only place a user's own data is
ever written, and **the pen** ([ADR-0001](0001-one-writer-per-session.md)) means
one writer per session at a time. The sync never merges anything: it uploads, it
restores once, and it listens during a live session.

**Reopening the backend choice** was considered, since Firestore's first-party
offline persistence was ADR-0002's main edge over Supabase and it is no longer
used for user data. Firebase stays: it still supplies the live-session listeners,
Google and Apple sign-in, Cloud Functions for deletion and the cloud wipe,
first-party Flutter packages, and a bill that rises linearly from $0, against
Supabase's flat $25/month step and idle-project pausing. The cloud's job has
shrunk to "cloud copy plus live-session channel", so a relational cloud shape
matters less than it did.

## Consequences

- **A first launch makes no server call before the first set is saved.** Sign-in,
  friends and live sessions need a connection; nothing else does.
- **Sign-in uses `signInWithCredential()` directly.** Anonymous sign-in and
  `linkWithCredential()` leave the design.
- **The app's upload queue is the only queue.** Firestore's offline persistence is
  off, because its per-UID queue would replay changes left at sign-out the next
  time that user signed in here. The app hands a change to Firestore only when
  online and marks it uploaded only on the server's acknowledgement, resending
  anything unacknowledged.
- **Uploads send values, never relative changes.** A Firebase engineer confirmed
  that a batch whose acknowledgement is lost can be applied twice
  ([firebase-android-sdk#8440](https://github.com/firebase/firebase-android-sdk/issues/8440)),
  so `increment` is unsafe. Fixed document IDs and value writes make every resend
  harmless.
- **First sign-in uploads in the background.** It is resumable after the app is
  killed and shows a counter until done. The user data counts as backed up only
  once it finishes. There is no client bulk writer; Firestore's 500/50/5 ramp-up
  guidance applies to the upload rate.
- **Keeping the phone's side over a non-empty cloud copy** calls a server function
  that wipes the account's data tree, reusing step 2 of
  [ADR-0005](0005-blaze-for-server-side-account-deletion.md)'s deletion function
  without deleting the account, and the upload starts once it replies. Keeping
  the cloud side clears the local database and downloads the cloud copy, as a
  restore does.
- **Sign-out stops uploading.** Changes not yet uploaded are counted in a warning
  and stay on the phone only; waiting for the upload is offered when online.
  Account deletion's "keep this phone's copy" never touches the local database,
  because the server's deletes never reach it.
- **The server refuses uploads from a replaced installation.** Every write carries
  the installation ID, and a Security Rule accepts it only when it matches the
  account's current installation record. This reverses the line in
  [Enforcing one installation per account](https://github.com/kingdragonfly43/gym-notes/issues/20)
  that the race should not be fixed with Security Rules. The race was harmless
  only while Firestore carried late writes onto the new installation; with a
  local store the new installation never listens to its own data, so late writes
  would silently split the cloud copy from the phone that owns it. It is still
  not a security boundary: the rule is there for consistency. A refused change is
  not lost; it stays on the replaced phone. Deleting the installation record also
  stops a deleted account's still-valid ID token recreating documents, though
  the daily deletion cleanup stays as a backstop for a legal obligation.
- **While any recorder is attached, every write into that session, and every pen
  change, goes to the cloud first and fails visibly offline**, for the owner as
  well as the recorder, and reaches the owner's local database through the
  session listener. Outside an attachment the owner writes locally first. This
  extends ADR-0001's "an offline pen holder's writes fail visibly" to everyone,
  because an owner taking the pen back offline would otherwise leave two writers.
- **A live session jumps the upload queue.** If the first-sign-in upload is still
  running at attach time, the session goes first and history fills in behind it,
  so a recorder may briefly see incomplete history and personal records.
- **The local database has its own schema version and upgrades on the phone.**
  That version describes local tables, not user data, so
  [ADR-0004](0004-force-update-over-schema-migration.md)'s rule that no schema
  version is stored in user data stands, and the cloud copy and export file stay
  expand-only under it.
- **The force-update document is read through Firestore without sign-in** and the
  app stores its last value itself, since Firestore's cache no longer does.
- **Restoring onto a new phone** downloads the whole cloud copy once, about 26,000
  reads for a heavy user, billed on Blaze rather than taken from everyone's quota.
