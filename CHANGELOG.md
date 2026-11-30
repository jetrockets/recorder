# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- A `--with_index_by_item_and_created_at` option on `recorder:install`, which
  generates a migration for an existing install that replaces the
  `(item_type, item_id)` index of `recorder_revisions` with the one the install
  migration creates. It builds the new index and drops the old one
  concurrently, so the table stays writable, and an interrupted run can be run
  again: it drops the invalid index an interrupted build leaves behind and
  builds it anew. It drops the old index only once the new one is in place, and
  raises, keeping the old index, if an index of the new name already exists on
  other columns or with a condition. The README's installation section covers
  the upgrade.

### Changed

- `recorder_info` in `Recorder::Rails::ControllerConcern` no longer includes
  `meta:`. Meta comes from `recorder_meta` alone, through the
  `set_recorder_meta` before_action. Code that read `recorder_info[:meta]`
  calls `recorder_meta` instead.
- Meta is computed where `set_recorder_meta` runs. `set_recorder_info` used to
  store it as well, so the later of the two callbacks decided it. A controller
  that moved `set_recorder_info` after its own before_action, by skipping it
  and adding it again, moves `set_recorder_meta` the same way, or
  `recorder_meta` runs before that before_action and its revisions record the
  meta computed there.
- `skip_before_action :set_recorder_meta` leaves meta unset, so revisions
  written in that request have no meta unless something else sets it, such as
  `Recorder.meta = {...}`. It used to change nothing, because
  `set_recorder_info` set meta as well.
- `Recorder::Rails::ControllerConcern#recorder_user_id` keeps the `id` of what
  `current_user` returns when it responds to `id`, and the value itself
  otherwise, such as an id or `nil`. An object that answers `id` only through
  `method_missing`, without `respond_to_missing?`, is kept as it is, so the
  revisions written in that request store a `nil` `user_id`. It used to give
  its `id`. Define `respond_to_missing?` on it, or override
  `recorder_user_id`. An `OpenStruct` without an `id` is kept the same way,
  where `recorder_user_id` used to return `nil`. An object that does not implement `respond_to?` at all,
  such as a `BasicObject` subclass without `method_missing`, makes
  `recorder_user_id` raise `NoMethodError` on every request. It used to be
  kept as the user, and the first save that wrote a revision raised
  `NoMethodError` instead.
- The `recorder:install` migration indexes `recorder_revisions` on
  `(item_type, item_id, created_at, id)`, as
  `index_recorder_revisions_on_item_and_created_at`, in place of
  `(item_type, item_id)`. The index has the order `ordered_by_created_at`
  sorts by, so the newest revisions of a record come off the index without a
  sort, and it serves every lookup the old one did. It is larger, since btree
  deduplication no longer applies to its keys. Existing installs keep their
  index until they run the migration from
  `--with_index_by_item_and_created_at`.

### Fixed

- `Recorder::Rails::ControllerConcern` calls `recorder_meta` once per request,
  from the `set_recorder_meta` before_action. It used to call it twice, so a
  `recorder_meta` that queries the database or calls a service did that work
  twice on every request, including requests that write nothing.
- `Recorder::Rails::ControllerConcern#recorder_user_id` calls `current_user`
  once per request. It used to call it twice whenever calling `id` on what it
  returned raised `NoMethodError`, as for an id or a Hash, so a `current_user`
  that looks the user up or decodes a token did that work twice on every
  request.
- A `NoMethodError` raised inside `current_user`, or inside the `id` of the
  record it returns, propagates from `recorder_user_id`. The first used to run
  `current_user` a second time before propagating. The second was swallowed and
  the record itself kept as the user, which the revision stored as a `nil`
  `user_id`.

## [2.0.0]

### Added

- `if:` and `unless:` options on `recorder`, which decide per record whether a
  create, update or destroy is recorded, as they do on a Rails callback. Each
  takes a method name as a Symbol, a Proc that takes the record or nothing,
  or `nil` for none, and any other value raises `ArgumentError`. A subclass
  inherits them, and a `recorder_options` override does not change them. They
  are checked only while recording is on, and `Recorder::Tape` called directly
  does not check them.
- A README section on upgrading to 2.0.0, ordered by what to change before,
  with and after the upgrade.
- README coverage of pointing `Revision#user` at a user model not named
  `User`, by declaring the association again with `class_name:`. No behaviour
  changes.

### Changed

- **Breaking.** `recorder` can be called once per class hierarchy, and calling
  it again, in the same class, a subclass or a parent, raises `ArgumentError`.
  Every call used to register the create, update and destroy callbacks anew, so
  a model that declared it twice wrote two identical revisions per event. A
  subclass that needs different options defines a `recorder_options` instance
  method instead. A declaration that runs twice on one class, such as one in a
  `to_prepare` block on a class that is not reloaded, raises too; it used to
  add another revision per event on every run.
- **Breaking.** `Recorder.info` raises `ArgumentError` for the columns Recorder
  writes itself: `created_at`, `id`, `item_type`, `item_id`, `event` and
  `data`. A `created_at` set through it used to overwrite every following
  revision's, so `created_at` was not reliably when the revision was written;
  to date revisions otherwise, set `action_date`. The other keys were silently
  overwritten by the revision's own values.
- **Breaking.** `recorder` raises `ArgumentError` for an option it does not
  know, in its own options or in an association's, so a misspelt one such as
  `ignores:` fails where it is written. It also raises for options that are not
  a hash, for an option name that is neither a symbol nor a string, for an
  option given both as a symbol and as a string, for `associations:` that is
  neither a hash nor an array, for an association name that is neither a symbol
  nor a string or is given as both, and for an association whose options are
  not a hash. These were stored and ignored, or failed when a record was saved.
  `async:` and `delay:` raise too, with a message saying asynchronous recording
  was removed.
- **Breaking.** The `recorder_options` class method returns the declared
  options frozen, as a plain `Hash` with symbol keys, even when they were
  declared as a `HashWithIndifferentAccess`, so a string key such as
  `recorder_options['ignore']` returns `nil`. Association names are symbols
  too. A `recorder_options` class method that changes `super` in place raises
  `FrozenError` from the first save that reads it, which rolls that save back;
  build a new hash, such as `super.merge(...)`. The `recorder_options` instance
  method returns a copy, which an override may change.

### Removed

- **Breaking.** Asynchronous recording: the `async:` and `delay:` options,
  `Recorder.config.async`, `Recorder.config.sidekiq_options` and
  `Recorder::Sidekiq::RevisionsWorker`, with the railtie that loaded it. Every
  revision is written in the save transaction, so the record and its revision
  commit or roll back together. The job was pushed from inside that transaction,
  so a save that rolled back still wrote a revision once the job ran, and the
  revision's `created_at` and `id` followed the job rather than the change.
  `async:` and `delay:` passed to `recorder` raise `ArgumentError`; they had
  no effect from 1.2.2 on, so remove them. Setting `Recorder.config.async` or
  `Recorder.config.sidekiq_options` raises `NoMethodError`. An app that set
  `Recorder.config.async = true` should set it to `false` on 1.x first and let
  the jobs already pushed finish, the scheduled and retrying ones included,
  before upgrading: a job left behind fails once the worker class is gone, and
  its revision is never written.
- **Breaking.** `Recorder.active_record_protected_attributes?`, which reported
  whether the `ProtectedAttributes` constant was defined.
- **Breaking.** The undocumented `recorder_dirty?` and `recorder_record?`
  instance methods of observed models. A model that overrode one, or set
  `@recorder_dirty = false` on a record, to skip recording is recorded, and
  code that calls one raises `NoMethodError`. Declare a rule about the model's
  records with `recorder if:` or `unless:`, and skip one call's changes with
  `recorder_disabled! { record.save }`.

### Fixed

- Options passed to `recorder` with string keys, such as `'ignore' => [...]`,
  are applied, in its own options and in an association's. They used to be
  ignored, and the model recorded as if they were not given.
- `recorder` keeps its own copy of the options, so changing the hash it was
  given afterwards changes nothing, and a `recorder_options` instance method
  that changes `super` in place changes only its own copy. Either used to
  change the options of the declaring class and every subclass for the rest of
  the process.
- **Breaking.** `Recorder.enabled = false` switches recording off, for the
  whole process. It used to report recording as off while every change was
  still recorded, so a script that set it, such as a backfill or a data
  migration, starts leaving no revisions behind.
- `recorder_disabled!` with a block restores the state it found, so one nested
  in another, or called while recording is already off, leaves it off. It used
  to turn recording back on when its block ended, and what followed was recorded.
- **Breaking.** The options passed to `recorder` — `ignore:`, `only:`,
  `associations:` and `changes:` — are applied again. Since 1.2.2 they were
  stored on the class while the recorder read them off the record, so every
  model fell back to the global configuration. Models that
  declare options now record what they asked for, which changes existing audit
  trails going forward:
  - `only:` and `ignore:` shrink the snapshot, and an update touching only
    excluded attributes no longer writes a revision.
  - A per-model `ignore:` replaces `Recorder.config.ignore` for that model, so
    globally ignored attributes it does not repeat start being recorded. The
    same holds for `only:`: an attribute it lists is recorded even if the
    global list ignores it. To keep the global list, repeat it, as in
    `ignore: [*Recorder.config.ignore, :token]`.
  - `associations:` adds an `associations` key to create and destroy revisions.

  A `recorder_options` instance method on the model still takes precedence, and
  replaces the declared options rather than merging with them.
- **Breaking.** A subclass, STI included, records under the options its parent
  passed to `recorder`. It used to record as if no options were given, so a
  subclass's revisions change shape the way a declaring model's do above.
- A `recorder_options` instance method defined as private is used. It used to
  be ignored, and the model recorded as if no options were given.
- **Breaking.** Revisions of an STI subclass store the base class name in
  `item_type`, the model's `polymorphic_name`, so `revisions` finds them. They
  stored the subclass name, which no Active Record lookup through `item` or
  `revisions` matches, so `revisions` on a subclass instance returned nothing.
  Queries that filter `item_type` by a subclass name stop matching new rows;
  filter by the base class, or by the snapshot's inheritance column. Existing
  rows are not rewritten; the README has a snippet that does it.
- An `action_date` set through `Recorder.info` is recorded, under a symbol or a
  string key. Every revision used to be dated with the server's `Date.today`
  instead, so a revision could not be backdated. A nil or blank one falls back
  to today.
- `Recorder.info` stores its keys as symbols, so a string key replaces the
  symbol one. Both used to be kept, and which reached the revision depended on
  the order they were set in.
- **Breaking.** `action_date` is today in the application's time zone,
  `Date.current`, whether the controller concern sets it or nothing does. It
  was the server's date, so an app whose `config.time_zone` differs from the
  server's records a different date for changes made near midnight. Existing
  rows keep the server's date, so a trail that spans the upgrade holds both.
- `Revision.ordered_by_created_at` orders revisions with the same `created_at`
  by `id`, newest first. They used to come back in whatever order the database
  returned them, so the latest of two revisions written in the same instant
  was not reliably `first`.
- **Breaking.** A revision records each association named in `associations:`
  as an `attributes` snapshot, on `create` and `destroy` only. It used to add
  the associated record's `saved_changes`, which describe that in-memory
  record's last save rather than the one being recorded. So a revision could
  claim an association changed when it had not, and an update touching only
  excluded attributes still wrote a revision whenever the associated record had
  been saved earlier in the process. An associated record's changes belong to
  its own revisions, so an edit saved through the item, with `autosave:` or
  nested attributes, is recorded only when the associated model records itself
  too. Replacing a `belongs_to` target shows up as the foreign key in the item's
  `changes`; replacing a `has_one` target shows up only in the associated
  records' own revisions. `update` revisions no longer carry `associations`.
- **Breaking.** `Revision#changed_associations` lists only the associations
  that hold changes, where it listed every recorded one.
  `Revision#association_changeset` returns `nil` when the revision holds no
  changes for that association, or when the item is gone or no longer has that
  association set. It used to raise `KeyError` or `NoMethodError`.
- **Breaking.** A `destroy` revision's `changes` hold only the entries from
  `changes:`, and the key is omitted when there are none. They used to carry
  the record's `saved_changes`, which `destroy` does not clear, so destroying a
  record saved earlier through the same instance repeated that save's diff, as
  if the deletion had changed those attributes. The `attributes` snapshot is
  unchanged. Existing destroy revisions keep the stale `changes`.
- `associations:` logs a warning, through the model's logger and once per model
  and process, when it names a collection (`has_many`,
  `has_and_belongs_to_many`) or a name that is not an association of the model.
  Both are still left out of the revision, as before, but used to be skipped
  without a word. A name that only a sibling subclass declares is skipped
  without a warning.
- **Breaking.** A revision that fails validation, or that a callback on
  `Recorder::Revision` halts, raises `Recorder::RevisionNotSaved`, a new
  subclass of `ActiveRecord::RecordNotSaved` whose `record` is the revision.
  It raises from the save of the observed record, `save` and `update` included,
  so the save rolls back, along with any transaction around it that does not
  rescue the error. Such a revision used to be dropped and the save went
  through without it. A transaction of your own that rescues the error
  commits the record without its revision. An app that adds validations or
  callbacks to `Recorder::Revision` sees them fail the save.
- **Breaking.** A revision's `attributes`, and the `attributes` of each
  association it records, hold the values the record last loaded from or
  saved to the database: an attribute assigned and never saved keeps its
  saved value. They used to be the in-memory values, which match the database
  after a `create` or an `update` but not after a `destroy`, which saves
  nothing, so a destroy revision could record values the deleted row never
  held. On `destroy`, an associated record that was never saved is left out of
  `associations`; the item's snapshot still holds the foreign key it was
  saved with. Existing rows are not rewritten.
- An app that loads a gem defining `ProtectedAttributes`, such as
  `protected_attributes_continued`, records revisions. `Recorder::Revision`
  declared `attr_accessible` whenever that constant was defined, and the list
  left out `item_type` and `item_id`, so every revision failed validation and
  was dropped.

## [1.4.0]

### Added

- README coverage of what a revision's `data` holds: the complete attribute
  snapshot on every event, when `changes` and `associations` are present, and
  which events record a revision at all. No behaviour changes — the snapshot is
  what the gem has always written, and it is now written down.
- A known issue for the `changes` key on `destroy` revisions, which describes
  the record's last update rather than the deletion.
- A `changes:` option on `recorder` that merges extra entries into a revision's
  `changes`. It takes a Proc evaluated on the record or the name of a method on it;
  both receive the event.

### Changed

- `Recorder::Revision` declares both `belongs_to :user` and `belongs_to :item`
  with `optional: true`. The associations have always been optional in practice,
  but only because the gem is required before the Active Record railtie applies
  `belongs_to_required_by_default`, so the reflections are built while the
  default is still off. Had that ordering ever shifted, every revision without a
  user would have failed validation, and so would every `destroy` revision,
  which is written after its item's row is deleted. `Tape::Record#record` calls
  `create`, not `create!`, so those revisions would have been dropped with
  nothing raised anywhere. Recorded revisions are unchanged.

### Fixed

- `Recorder::Changeset#previous` and `#next` no longer raise `NoMethodError` when
  the changes carry a key that is not an attribute of the model, and skip values
  that are not a two-element `[old, new]` pair rather than indexing into them.

## [1.3.0] - 2026-09-16

### Added

- Support for Rails 7.0, 7.1, 7.2, 8.0, and 8.1. Rails 6.1 remains supported.
- Support for Ruby 3.3 and 3.4. Ruby 3.0 remains the minimum.
- Declared and tested the supported Ruby versions (#10).
- The specs and RuboCop now run in GitHub Actions (#9).
- Releases are published to RubyGems.org from GitHub Actions when a version tag
  is pushed (#22).
- Gem metadata: `source_code_uri`, `changelog_uri`, `bug_tracker_uri`, and
  `rubygems_mfa_required`.
- README coverage of the public API: configuration, `Recorder.meta=`,
  `recorder_disabled!`, and the association tracking options (#20).

### Changed

- `activerecord` and `activesupport` requirements widen from `~> 6.1` to
  `>= 6.1, < 9`, and the `< 3.4` Ruby ceiling is removed. Rails 6.1 and 7.0
  cannot run on Ruby 3.4; every other combination is exercised in CI.
- The released gem now ships only `lib/`, the README, the LICENSE, and this
  changelog. Previous releases also carried repository scaffolding — CI
  configuration, `Rakefile`, `bin/`, and dotfiles — that a host app never loads.
- `recorder_revisions.item_id` and `recorder_revisions.user_id` are now
  `bigint`. Rails has defaulted primary keys to `bigint` since 5.1, so the
  `integer` columns could not hold a key from any table this gem audits once it
  passed 2,147,483,647. No release since Rails 5.0 shipped a migration that could
  run; installs from the 0.1.x line on Rails 4 have the narrow columns and are
  unaffected, because the gem ships no migration that alters an existing table
  (#18).

### Removed

- `pg` is no longer a runtime dependency. Revisions still require PostgreSQL
  column types, but the adapter is the host application's to declare, so the
  gem no longer forces `pg` into its bundle.
- The `--with_partitions` generator option. It dispatched to a template that was
  never added to the gem, so the run wrote the first migration and then aborted,
  leaving a partial install. It never completed once (#18).
- The `--with_number_column` generator option. The `number` column it added was
  never read by the gem, and the migration it generated could not run on any
  Rails this gem supports, so there is no working installed base. Anyone who has
  the column keeps it — the counter lives in a trigger in their own schema,
  which this does not touch, and the gem never writes the column. Optional
  cleanup, including a working `DROP TRIGGER`, is in #14 — the `down` the gem
  originally shipped is a syntax error and cannot roll it back (#14).

### Fixed

- Asynchronous recording no longer enqueues job arguments Sidekiq rejects. The
  `meta` hash supplied through `Recorder.meta=` reached the worker with its
  original keys and values, and Sidekiq raises on arguments that are not JSON
  native from 7.0 onwards. Because the raise happened inside an `after_create`,
  it rolled back the host application's own write. The enqueued payload is now
  normalised to JSON natives in full (#19).
- `rails generate recorder:install` now produces migrations that run. The
  templates subclassed a bare `ActiveRecord::Migration`, which Rails has
  rejected since 5.0, so `rails db:migrate` raised on the only documented way to
  install the gem. The version is templated from the host app's Rails (#18).
- `Recorder.version` returns the version instead of raising `TypeError`. It
  scoped into `VERSION::STRING`, but `VERSION` is a `String` (#17).
- `recorder_disabled!` re-enables recording when the block raises. The re-enable
  was skipped on the exception path, so recording stayed off for the rest of the
  request or job and every later save went silently unaudited (#17).
- Made the spec suite runnable and trustworthy again (#8).

## [1.2.3] - 2023-04-25

### Fixed

- A revision is created when an item's associations change.
- No revision is created for an `:update` event when nothing changed.

## [1.2.2] - 2022-11-17

### Fixed

- Refactoring for full Rails 6 compatibility.

## [1.2.1] - 2022-11-16

### Fixed

- Fixed parsing of empty associations.

## [1.2.0] - 2022-11-15

### Added

- Rails 6 support.

## [1.1.1] - 2021-09-13

Releases at and before 1.1.1 predate this changelog. See the
[commit history](https://github.com/jetrockets/recorder/commits/master) for
details.

[Unreleased]: https://github.com/jetrockets/recorder/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/jetrockets/recorder/compare/v1.4.0...v2.0.0
[1.4.0]: https://github.com/jetrockets/recorder/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/jetrockets/recorder/compare/v1.2.3...v1.3.0
[1.2.3]: https://github.com/jetrockets/recorder/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/jetrockets/recorder/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/jetrockets/recorder/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/jetrockets/recorder/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/jetrockets/recorder/releases/tag/v1.1.1
