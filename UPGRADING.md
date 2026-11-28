# Upgrading

1. Identify the sample module being used and review its README and Composer constraints.
2. Confirm compatibility with the target Magento and PHP versions.
3. Back up source and configuration; keep secrets outside version control.
4. Test changes in a non-production Magento environment.
5. Apply Composer and module setup/upgrade steps required by the target release.
6. Run the relevant module unit tests and verify its primary workflow. For payment samples, test authorization, capture, void, callback validation, and order-state transitions using mocks or provider sandbox credentials.
7. Review logs and retain a rollback plan.

Do not assume that an upgrade path for one sample applies to other modules in this repository. Document module-specific breaking changes before rollout.
