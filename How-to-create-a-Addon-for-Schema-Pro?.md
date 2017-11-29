```
Example Addon: https://github.com/brainstormforce/wp-schema-pro-addon
```
**Schema Pro** is a fully extendable project. Schema Pro plugin providing multiple filters using those you can add new Schema type as well as you can extend existing fields or current schema type.

**Schema Pro Addon**, is a sample plugin which used to add _Organization_ schema using **_wp_schema_pro_schema_meta_fields_**. Important notes to remember while creating a new Schema Pro Addon.

**Important Points**
---

**Note:** Before checking following steps, decide your new "schema_type_key". The key should not have space or special characters except underscore(_) or hyphen(-).

1. While appending new array for new schema type in _wp_schema_pro_schema_meta_fields_ filter, in that time It's main index key should have prefix `bsf-aiosrs-` with _schema_type_key_. **Example:** `bsf-aiosrs-organization`.
2. Markup file format must be same as Sample Example markup. Remeber file name should a combination of `class-bsf-aiosrs-pro-schema-{schema_type_key}`.
3. Markup class name's format must be as `BSF_AIOSRS_Pro_Schema_{schema_type_key}`, If _schema_type_key_ is `organization` then class name should be `BSF_AIOSRS_Pro_Schema_Organization` or If _schema_type_key_ is `home-page` then class name should be `BSF_AIOSRS_Pro_Schema_Home_Page`.

**Create New Field**
---
**Example**
```
'field-key' => array(
	'label'    => esc_html__( 'Name', 'textdomain' ),
	'type'     => 'text',
	'default'  => 'none',
	'required' => true,
);
```