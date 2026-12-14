Changelog
=========

2.0.0b3 (unreleased)
--------------------

- `fti_configuration` no longer sets an empty `localroles` on the fti when reading it: plone.protect
  redirected the GET to `@@confirm-action` on Plone 5.2+.
  [chris-adam]
- Checked `plone.app.contenttypes` in the test layers with `importlib.metadata`, `pkg_resources` is gone with setuptools 82+.
  [chris-adam]
- Used pkgutil-style namespace packages, so PEP 420 packages of the same namespace are not hidden.
  [chris-adam]
- Added Plone 6.2 support.
  [chris-adam]


2.0.0b2 (2026-08-14)
--------------------

- Replaced `json.loads` with `ast.literal_eval` (DMS-1218).
  [chris-adam]

2.0.0b1 (2026-06-19)
--------------------

- Added `utils.register_affected_portal_type`and `utils.get_affected_portal_types` to get and store portal types concerned by local roles changes.
  [sgeulette]
- Do not update security if request contains DEFER_SECURITY_UPDATE value (skips reindexObjectSecurity).
  [sgeulette]
- Corrected tests setup
  [sgeulette]
- Corrected json format in related field
  [sgeulette]

2.0.0b0 (2026-01-15)
--------------------

- Added Plone 6.1 version in buildout.
  [chris-adam, sgeulette]
- Added `dexterity.localroles.related_parent_with_portal` utility to include Plone Site in related parent search.
  [sgeulette]
- Added Plone 6 uninstall profile.
  [chris-adam]
- Improved security of 'related' field by restricting its value to JSON.
  [chris-adam]

2.0.0a (2023-11-28)
-------------------

- Plone 4.3 and 6.0 compliant
  [sgeulette]

1.6 (2022-07-01)
----------------

- Added 'rel' (related) handling in `utils.update_roles_in_fti`
  [sgeulette]
- Added 'rem' action in `utils.update_roles_in_fti`
  [sgeulette]
- Added 'portal_type' parameter in `utils.fti_configuration`
  [sgeulette]

1.5 (2021-08-27)
----------------

- Added `update_roles_in_fti` method to update local roles in a config.
  [sgeulette]
- Added `update_security_index` method to update security index
  [sgeulette]

1.4 (2019-06-23)
----------------

- Safe dict key access
  [sgeulette]
- Added css id in configuration form.
  [sgeulette]

1.3 (2018-11-06)
----------------

- Use safely state title in unicode.
  [sgeulette]

1.2 (2017-05-30)
----------------

- Refactored utils method
  [sgeulette]
- Added method to delete related uid annotation.
  [sgeulette]

1.1 (2016-04-18)
----------------

- Useless subscriber removed.
  [sgeulette]

1.0 (2015-11-24)
----------------

- Use only local roles in vocabulary.
  [sgeulette]
- Store all configuration in one fti attribute 'localroles'.
  Useful for dexterity.localrolesfield to avoid a field name is an existing attribute
  [sgeulette]
- Add a related field to store a text configuration that will be used to set related objects local roles.
  [sgeulette]
- Add related search utility
  [sgeulette]
- Change related local roles on transition, on addition, on removal, on moving, on configuration changes
  [sgeulette]
- Add an adapter for related local roles
  [sgeulette]
- Simplify code
  [sgeulette]

0.2 (2015-06-02)
----------------

- Avoid exception on site deletion
  [sgeulette]


0.1 (2014-10-24)
----------------

- Various improvements
  [mpeeters, sgeulette]
- Added tests
  [sgeulette]
- Some improvements
  [sgeulette]
- Add validation on configuration view
  [mpeeters]
- Add localroles configuration view
  [mpeeters]
- Add an adapter for borg.localrole
  [mpeeters]
