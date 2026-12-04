.. _dev-integrations-import-export-roles:

Role Import and Export
======================

Back-office user roles (``Oro\Bundle\UserBundle\Entity\Role``) support bulk import and export together with their ACL privileges. Unlike the standard CSV import and export, roles are exchanged as JSON so that the file can contain the nested permission structure. The import and export building blocks work with any ``Oro\Bundle\UserBundle\Entity\AbstractRole`` subclass, so you can reuse them for a custom role entity.

This page describes the JSON file format and how to enable the same import and export capability for another ``AbstractRole`` subclass.

.. contents:: :local:

File Format
-----------

Export produces a JSON array of role objects. A role object contains the role code and label, the optional organization, the values of extended (custom) fields, and the permissions. Extended fields with scalar values and fields of the ``json``, ``array``, and ``simple_array`` types with a list of scalar values are included; relations are not. The following example shows a back-office role:

.. code-block:: json

    {
        "role": "ROLE_MANAGER",
        "label": "Manager",
        "extendedData": {},
        "permissions": {
            "entity": {
                "Oro\\Bundle\\UserBundle\\Entity\\Role": { "VIEW": 5, "CREATE": 0 }
            },
            "action": {
                "oro_importexport_export": { "EXECUTE": 5 }
            },
            "workflow": {
                "b2b_flow_alternative_checkout": {
                    "VIEW_WORKFLOW": 0,
                    "PERFORM_TRANSITIONS": 0,
                    "_fields": {
                        "b2b_flow_alternative_checkout::__start__||enter_billing_address": {
                            "PERFORM_TRANSITION": 5
                        }
                    }
                }
            }
        }
    }

The ``permissions`` object groups privileges by ACL extension: ``entity``, ``action`` (capabilities), and ``workflow``. The available extensions come from the ``oro_user.privileges`` configuration. Entity and workflow groups use the ``_fields`` key for field-level and transition privileges. Each permission value is a numeric access level from ``0`` (``AccessLevel::NONE_LEVEL``) to ``5`` (``AccessLevel::SYSTEM_LEVEL``), as defined by ``Oro\Bundle\SecurityBundle\Acl\AccessLevel``. Capabilities use ``0`` (disabled) and ``5`` (enabled). The export includes only capabilities of the default ACL group, the same as the role edit page.

The platform ``Role`` entity has no organization. With the Enterprise ``OrganizationProBundle``, the decorated normalizer adds the ``organization`` field (``{"name": "..."}``) for a role that belongs to an organization. System-wide roles do not have this field. On import, the field works as follows:

* An absent key keeps the organization of an existing role. A new role gets the current organization of the importing user, or becomes system-wide if this organization is the global one.
* An explicit ``null`` makes the role system-wide only when the importing user works in the global organization. Otherwise, the role gets the current organization of the user, and the import reports a warning.
* A ``{"name": "..."}`` value assigns the organization with this name. The organization must exist and must be the current organization of the importing user. A user who works in the global organization can name any organization that they are a member of. Otherwise, the row is rejected.

An existing role can be updated only if its organization is accessible to the importing user by the same rules. The importing user also needs the ``EDIT`` permission on the role in their current organization. This check is the same as on the role edit page, where ``Oro\Bundle\UserProBundle\Acl\Voter\RoleVoter`` decides on access. All organization denials report the same error: "You do not have access to the organization of this record." The translation key of the message is defined in the ``Oro\Bundle\UserBundle\ImportExport\Checker\OrganizationAccessChecker::ACCESS_DENIED_MESSAGE_KEY`` constant.

.. note:: The role import processes the file in chunks of 10 rows, because saving the ACL privileges of a role takes time that grows with the number of existing roles. Each chunk is committed separately, so a failed chunk does not roll back the chunks that were already imported. The validation job splits the file into chunks of the same size, so that the validation reports the same duplicate rows as the import.

.. note:: Import merges privileges. Identities that are absent from the file are left unchanged, not cleared, and so are the permissions of an identity that the file lists only partially. A partial file updates only the privileges it contains.

.. _dev-integrations-import-export-roles-enable:

Enable Role Import and Export for a Custom Entity
-------------------------------------------------

The steps below enable JSON import and export with ACL privileges for a custom ``AbstractRole`` subclass.

The examples use a fictional ``Acme\Bundle\DemoBundle\Entity\PortalRole`` entity and reuse the platform building blocks of the ``Role`` implementation.

* `Implement the Normalizer`_
* `Implement the Import Strategy`_
* `Register the Services`_
* `Provide the Export and Import Configuration`_
* `Define the Batch Jobs`_
* `Enable the Buttons in the UI`_

Implement the Normalizer
^^^^^^^^^^^^^^^^^^^^^^^^

The normalizer converts a role to and from its array representation. On export, it adds the ``permissions`` payload produced by ``Oro\Bundle\UserBundle\ImportExport\Handler\ImportExportAclRoleHandler::exportPrivileges()``. In short mode, which is used for a nested reference from another entity, it returns the identity fields only. The full ACL payload is exported only for the role itself. On import, the normalizer does not decode the permissions. The import strategy reads them from the raw row data.

.. code-block:: php
    :caption: src/Acme/Bundle/DemoBundle/ImportExport/Serializer/PortalRoleNormalizer.php

    namespace Acme\Bundle\DemoBundle\ImportExport\Serializer;

    use Acme\Bundle\DemoBundle\Entity\PortalRole;
    use Oro\Bundle\ImportExportBundle\Serializer\Normalizer\AbstractContextModeAwareNormalizer;
    use Oro\Bundle\ImportExportBundle\Serializer\Normalizer\ConfigurableEntityNormalizer;
    use Oro\Bundle\UserBundle\ImportExport\Handler\ImportExportAclRoleHandler;

    class PortalRoleNormalizer extends AbstractContextModeAwareNormalizer
    {
        public function __construct(private readonly ImportExportAclRoleHandler $aclRoleHandler)
        {
            parent::__construct(
                [ConfigurableEntityNormalizer::FULL_MODE, ConfigurableEntityNormalizer::SHORT_MODE],
                ConfigurableEntityNormalizer::FULL_MODE
            );
        }

        #[\Override]
        public function normalize(
            mixed $data,
            ?string $format = null,
            array $context = []
        ): array|string|int|float|bool|\ArrayObject|null {
            if (!$data instanceof PortalRole) {
                return [];
            }

            $result = ['role' => $data->getRole(), 'label' => $data->getLabel()];
            if (ConfigurableEntityNormalizer::FULL_MODE !== $this->getMode($context)) {
                return $result;
            }

            $privileges = $this->aclRoleHandler->exportPrivileges($data);
            if ($privileges) {
                $result['permissions'] = $privileges;
            }

            return $result;
        }

        #[\Override]
        public function denormalize($data, string $type, ?string $format = null, array $context = []): mixed
        {
            $role = new PortalRole();
            if (!\is_array($data)) {
                return $role;
            }

            $roleCode = \is_string($data['role'] ?? null) ? $data['role'] : '';
            if ('' !== $roleCode) {
                // false keeps the code as is instead of adding a random unique suffix
                $role->setRole($roleCode, false);
            }
            // The label is required, so a missing or non-scalar value becomes an empty one and fails validation.
            $role->setLabel(\is_scalar($data['label'] ?? null) ? (string)$data['label'] : '');

            return $role;
        }

        #[\Override]
        public function supportsNormalization($data, ?string $format = null, array $context = []): bool
        {
            return $data instanceof PortalRole;
        }

        #[\Override]
        public function supportsDenormalization($data, string $type, ?string $format = null, array $context = []): bool
        {
            return PortalRole::class === $type && \is_array($data);
        }

        #[\Override]
        public function getSupportedTypes(?string $format): array
        {
            return [PortalRole::class => true];
        }
    }

Register the normalizer with the ``oro_importexport.normalizer`` tag and a priority higher than the default ``ConfigurableEntityNormalizer``, so that this normalizer defines the shape of the role in every context.

Implement the Import Strategy
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The strategy extends ``Oro\Bundle\UserBundle\ImportExport\Strategy\AbstractRoleWithPrivilegesStrategy``. This abstract class contains the shared import flow for role entities:

* It rejects a row whose role code or label was already processed earlier in the same batch.
* It generates a role code for a new role whose row has no code. The permissions are saved before the role is flushed, so the role needs its code immediately.
* It keeps the code of an existing role unchanged and reports a warning if the row requests a different code. A row without a code that matches an existing role by label updates this role without an error.
* It applies the permissions from the ``permissions`` key of the raw row and reports the permissions it cannot apply as warnings. If the value is a string that is not valid JSON, it reports an error and does not change the permissions.
* In validation mode, it only validates the permissions and does not save them.

You implement only the ``getRoleClass()`` and ``findExistingRole()`` methods. The abstract strategy overrides ``findExistingEntity()`` itself, so do not override it in the subclass. To add organization handling, override the ``processInOrganizationContext()`` method, as the Enterprise ``Oro\Bundle\OrganizationProBundle\ImportExport\Strategy\RoleWithPrivilegesStrategy`` class does. To check duplicate labels in the same batch separately for each scope, for example, for each organization, override the ``getLabelDuplicateScopeKey()`` method.

For the behavior these rules produce, see :ref:`How Roles Are Matched and Updated on Import <user-guide-user-management-permissions-roles--import-rules>` in the user documentation.

Add a finder that mirrors ``Oro\Bundle\UserBundle\ImportExport\Finder\RoleFinder``. The finder prefers a match by role code over a match by label. If several roles have the same label, it throws ``Oro\Bundle\UserBundle\ImportExport\Exception\AmbiguousRoleLabelException``, and the strategy rejects the row:

.. code-block:: php
    :caption: src/Acme/Bundle/DemoBundle/ImportExport/Finder/PortalRoleFinder.php

    namespace Acme\Bundle\DemoBundle\ImportExport\Finder;

    use Acme\Bundle\DemoBundle\Entity\PortalRole;
    use Doctrine\Persistence\ManagerRegistry;
    use Oro\Bundle\UserBundle\ImportExport\Exception\AmbiguousRoleLabelException;

    class PortalRoleFinder
    {
        public function __construct(private readonly ManagerRegistry $managerRegistry)
        {
        }

        public function findOneByRoleOrLabel(?string $roleCode, ?string $label): ?PortalRole
        {
            $repository = $this->managerRegistry->getRepository(PortalRole::class);

            if ($roleCode) {
                $existing = $repository->findOneBy(['role' => $roleCode]);
                if ($existing) {
                    return $existing;
                }
            }

            if (!$label) {
                return null;
            }

            $matches = $repository->findBy(['label' => $label], null, 2);
            if (\count($matches) > 1) {
                throw AmbiguousRoleLabelException::forLabel($label);
            }

            return $matches[0] ?? null;
        }
    }

Then implement the strategy. The abstract strategy calls ``findExistingRole()`` once for each row and reuses the result in the parent add-or-replace flow, so the finder does not query the database twice for the same row:

.. code-block:: php
    :caption: src/Acme/Bundle/DemoBundle/ImportExport/Strategy/PortalRoleImportStrategy.php

    namespace Acme\Bundle\DemoBundle\ImportExport\Strategy;

    use Acme\Bundle\DemoBundle\Entity\PortalRole;
    use Acme\Bundle\DemoBundle\ImportExport\Finder\PortalRoleFinder;
    use Oro\Bundle\UserBundle\Entity\AbstractRole;
    use Oro\Bundle\UserBundle\ImportExport\Strategy\AbstractRoleWithPrivilegesStrategy;

    class PortalRoleImportStrategy extends AbstractRoleWithPrivilegesStrategy
    {
        private PortalRoleFinder $roleFinder;

        public function setRoleFinder(PortalRoleFinder $roleFinder): void
        {
            $this->roleFinder = $roleFinder;
        }

        #[\Override]
        protected function getRoleClass(): string
        {
            return PortalRole::class;
        }

        #[\Override]
        protected function findExistingRole(AbstractRole $role): ?AbstractRole
        {
            return $this->roleFinder->findOneByRoleOrLabel($role->getRole(), $role->getLabel());
        }
    }

Register the Services
^^^^^^^^^^^^^^^^^^^^^

Register the ACL role handler, normalizer, finder, strategy, and import and export processors. The ACL role handler uses the ``oro_user.importexport.acl_role_handler.abstract`` service as the parent. This parent service provides all constructor arguments of ``ImportExportAclRoleHandler``, including the JSON encoder and decoder of the permissions. Tag the ACL role handler as a listener of the ``oro.import_export.after_job_execution`` event with the ``onAfterJobExecution`` method. The handler clears the ACL cache when it saves privileges, and the listener clears it again after the import job transaction is committed or rolled back. Otherwise, the cache can keep privileges that a rolled-back import did not save. The strategy uses the ``oro_importexport.strategy.configurable_add_or_replace`` service as the parent.

.. code-block:: yaml
    :caption: src/Acme/Bundle/DemoBundle/Resources/config/importexport.yml

    services:
        acme_demo.importexport.data_converter.portal_role:
            parent: oro_importexport.data_converter.default
            class: Oro\Bundle\UserBundle\ImportExport\Converter\RoleImportExportDataConverter

        acme_demo.importexport.acl_role_handler:
            parent: oro_user.importexport.acl_role_handler.abstract
            calls:
                # only capabilities of the default ACL group, the same as the role edit page
                - [addExtensionFilter, ['action', '']]
            tags:
                - { name: kernel.event_listener, event: oro.import_export.after_job_execution, method: onAfterJobExecution }

        acme_demo.importexport.normalizer.portal_role:
            class: Acme\Bundle\DemoBundle\ImportExport\Serializer\PortalRoleNormalizer
            arguments:
                - '@acme_demo.importexport.acl_role_handler'
            tags:
                - { name: oro_importexport.normalizer, priority: 100 }

        acme_demo.importexport.finder.portal_role:
            class: Acme\Bundle\DemoBundle\ImportExport\Finder\PortalRoleFinder
            arguments:
                - '@doctrine'

        acme_demo.importexport.strategy.portal_role:
            class: Acme\Bundle\DemoBundle\ImportExport\Strategy\PortalRoleImportStrategy
            parent: oro_importexport.strategy.configurable_add_or_replace
            calls:
                - [setAclRoleHandler, ['@acme_demo.importexport.acl_role_handler']]
                - [setRoleFinder, ['@acme_demo.importexport.finder.portal_role']]
                - [setJobExecutor, ['@oro_importexport.job_executor']]
                - [setSecurityIdentityRetrievalStrategy, ['@oro_security.security.acl.security_identity_retrieval_strategy.cacheable']]
            tags:
                - { name: kernel.reset, method: reset }

        acme_demo.importexport.processor.import.portal_role:
            parent: oro_importexport.processor.import_abstract
            calls:
                - [setDataConverter, ['@acme_demo.importexport.data_converter.portal_role']]
                - [setStrategy, ['@acme_demo.importexport.strategy.portal_role']]
            tags:
                - { name: oro_importexport.processor, type: import, entity: 'Acme\Bundle\DemoBundle\Entity\PortalRole', alias: acme_portal_role }
                - { name: oro_importexport.processor, type: import_validation, entity: 'Acme\Bundle\DemoBundle\Entity\PortalRole', alias: acme_portal_role }

        acme_demo.importexport.processor.export.portal_role:
            parent: oro_importexport.processor.export_abstract
            calls:
                - [setDataConverter, ['@acme_demo.importexport.data_converter.portal_role']]
            tags:
                - { name: oro_importexport.processor, type: export, entity: 'Acme\Bundle\DemoBundle\Entity\PortalRole', alias: acme_portal_role }

The ``RoleImportExportDataConverter`` data converter keeps the exported record as is, so the nested ``permissions`` structure is written to JSON without flattening its keys.

Provide the Export and Import Configuration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

An import and export configuration provider connects the entity, the processor alias, and the batch jobs. It also selects the export file format with the ``FIELD_EXPORT_OUTPUT_FORMAT`` option. ``Oro\Bundle\ImportExportBundle\Configuration\ImportExportConfiguration`` implements ``Oro\Bundle\ImportExportBundle\Configuration\ExportOutputFormatAwareInterface``. ``Oro\Bundle\ImportExportBundle\Async\Topic\PreExportTopic`` finds the configuration with the requested export job name under the processor alias and uses its output format, so register the configuration provider with the same alias as the export processor. Without this option, the export uses the default CSV format.

The ``FIELD_IMPORT_COLUMNS_NOTICE`` option replaces the default notice of the import dialog, which describes CSV files.

.. code-block:: php
    :caption: src/Acme/Bundle/DemoBundle/ImportExport/Configuration/PortalRoleImportExportConfigurationProvider.php

    namespace Acme\Bundle\DemoBundle\ImportExport\Configuration;

    use Acme\Bundle\DemoBundle\Entity\PortalRole;
    use Oro\Bundle\ImportExportBundle\Configuration\ImportExportConfiguration;
    use Oro\Bundle\ImportExportBundle\Configuration\ImportExportConfigurationInterface;
    use Oro\Bundle\ImportExportBundle\Configuration\ImportExportConfigurationProviderInterface;
    use Symfony\Contracts\Translation\TranslatorInterface;

    class PortalRoleImportExportConfigurationProvider implements ImportExportConfigurationProviderInterface
    {
        public function __construct(private readonly TranslatorInterface $translator)
        {
        }

        #[\Override]
        public function get(): ImportExportConfigurationInterface
        {
            return new ImportExportConfiguration([
                ImportExportConfiguration::FIELD_ENTITY_CLASS => PortalRole::class,
                ImportExportConfiguration::FIELD_EXPORT_JOB_NAME => 'acme_portal_role_export_to_json',
                ImportExportConfiguration::FIELD_EXPORT_PROCESSOR_ALIAS => 'acme_portal_role',
                ImportExportConfiguration::FIELD_IMPORT_JOB_NAME => 'acme_portal_role_import_from_json',
                ImportExportConfiguration::FIELD_IMPORT_PROCESSOR_ALIAS => 'acme_portal_role',
                ImportExportConfiguration::FIELD_IMPORT_VALIDATION_JOB_NAME => 'acme_portal_role_import_validation_from_json',
                ImportExportConfiguration::FIELD_IMPORT_COLUMNS_NOTICE => $this->translator->trans(
                    'acme.demo.portal_role.import.columns_notice'
                ),
                ImportExportConfiguration::FIELD_IMPORT_FORM_FILE_ACCEPT_ATTRIBUTE => '.json,application/json',
                ImportExportConfiguration::FIELD_IMPORT_FORM_FILE_MIME_TYPES => ['application/json'],
                ImportExportConfiguration::FIELD_EXPORT_OUTPUT_FORMAT => 'json',
                ImportExportConfiguration::FIELD_EXPORT_BUTTON_LABEL => $this->translator->trans(
                    'acme.demo.portal_role.export.label'
                ),
            ]);
        }
    }

Register the provider with the ``oro_importexport.configuration`` tag and an alias:

.. code-block:: yaml
    :caption: src/Acme/Bundle/DemoBundle/Resources/config/importexport.yml

    services:
        acme_demo.importexport.configuration_provider.portal_role:
            class: Acme\Bundle\DemoBundle\ImportExport\Configuration\PortalRoleImportExportConfigurationProvider
            arguments:
                - '@translator'
            tags:
                - { name: oro_importexport.configuration, alias: acme_portal_role }

.. tip:: To add the **Export Filtered** and **Export Selected** options, register two more configuration providers under the same alias. Each provider needs its own export job that uses the ``oro_datagrid.importexport.export_filtered_reader`` or ``oro_datagrid.importexport.export_selected_reader`` reader. Pass the datagrid name in ``FIELD_ROUTE_OPTIONS`` with the ``Oro\Bundle\DataGridBundle\ImportExport\FilteredEntityReader::FILTERED_RESULTS_GRID`` or ``Oro\Bundle\DataGridBundle\ImportExport\SelectedEntityReader::SELECTED_RESULTS_GRID`` key. For the selected-rows export, you can also pass the message displayed when no row is selected with the ``SelectedEntityReader::EMPTY_SELECTION_MESSAGE`` key. If no row is selected, the grid displays this message and does not start the export. If the export job receives the ``SELECTED_RESULTS_GRID`` option without the selection parameters, the reader returns no records instead of exporting all records. For an example, see the ``Oro\Bundle\UserBundle\ImportExport\Configuration\FilteredRolesExportConfigurationProvider`` and ``Oro\Bundle\UserBundle\ImportExport\Configuration\SelectedRolesExportConfigurationProvider`` classes and the ``oro_user_role_export_filtered_to_json`` and ``oro_user_role_export_selected_to_json`` jobs.

Define the Batch Jobs
^^^^^^^^^^^^^^^^^^^^^

Declare the batch jobs that the configuration provider refers to. The export job uses the ``oro_importexport.writer.json_pretty`` JSON writer. The import and validation jobs use the ``oro_importexport.reader.json`` JSON reader.

.. code-block:: yaml
    :caption: src/Acme/Bundle/DemoBundle/Resources/config/batch_jobs.yml

    connector:
        name: oro_importexport
        jobs:
            acme_portal_role_export_to_json:
                title: "Portal Role Export to JSON"
                type: export
                steps:
                    export:
                        title: export
                        class: Oro\Bundle\BatchBundle\Step\ItemStep
                        services:
                            reader: oro_importexport.reader.entity
                            processor: oro_importexport.processor.export_delegate
                            writer: oro_importexport.writer.json_pretty
                        parameters: ~

            acme_portal_role_import_from_json:
                title: "Portal Role Import from JSON"
                type: import
                steps:
                    import:
                        title: import
                        class: Oro\Bundle\BatchBundle\Step\CumulativeItemStep
                        services:
                            reader: oro_importexport.reader.json
                            processor: oro_importexport.processor.import_delegate
                            writer: oro_importexport.writer.cumulative
                        parameters:
                            batch_size: 10

            acme_portal_role_import_validation_from_json:
                title: "Portal Role Import Validation from JSON"
                type: import_validation
                steps:
                    import_validation:
                        title: import_validation
                        class: Oro\Bundle\BatchBundle\Step\ItemStep
                        services:
                            reader: oro_importexport.reader.json
                            processor: oro_importexport.processor.import_validation_delegate
                            writer: oro_importexport.writer.doctrine_clear
                        parameters:
                            batch_size: 10

Enable the Buttons in the UI
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To display the import and export buttons on the grid page, include the ``buttons_from_configuration.html.twig`` template with the alias. The template reads every configuration registered under the alias. It displays one export option for each configuration that has an export processor, and an **Import file** button if any configuration has an import processor.

.. code-block:: html+jinja
    :caption: src/Acme/Bundle/DemoBundle/Resources/views/PortalRole/index.html.twig

    {% block navButtons %}
        {% include '@OroImportExport/ImportExport/buttons_from_configuration.html.twig' with {
            'alias': 'acme_portal_role'
        } %}

        {# ... #}
    {% endblock %}

.. seealso::

    :ref:`Extend Entities to Support Bulk Import and Export <import-export-customization>` describes the base processors, jobs, and UI wiring that this feature builds on.

    :ref:`Import and Export Roles <user-guide-user-management-permissions-roles--import-export>` in the user documentation describes the feature for back-office users.
