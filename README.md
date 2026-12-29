Last updated: 2026-12-02

# مكتبة graphene للغة APL

واجهات GraphQL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `graphene`.

## التثبيت

```
عمار مكتبة تحميل graphene
```

أو من داخل مشروعك:

```apl
استورد graphene
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `graphene`، فلازم تكون متسطبة:

```
pip install graphene
```

## الكلمات اللي بتضيفها

**236 عنصراً عربياً** (الدوال: 227، الثوابت: 9).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `غرافين_أنواع_أساس_64_أساس_64` | `graphene.types.base64.Base64` | دالة |
| `غرافين_أنواع_أساس_64_أساس_64_بارس_قيمة` | `graphene.types.base64.Base64.parse_value` | دالة |
| `غرافين_أنواع_أساس_64_أساس_64_بارس_ليتيرال` | `graphene.types.base64.Base64.parse_literal` | دالة |
| `غرافين_أنواع_أساس_64_أساس_64_سيرياليز` | `graphene.types.base64.Base64.serialize` | دالة |
| `غرافين_أنواع_أساس_أساس_خيارات` | `graphene.types.base.BaseOptions` | دالة |
| `غرافين_أنواع_أساس_أساس_خيارات_فريز` | `graphene.types.base.BaseOptions.freeze` | دالة |
| `غرافين_أنواع_أساس_أساس_نوع` | `graphene.types.base.BaseType` | دالة |
| `غرافين_أنواع_أساس_أساس_نوع_إنشاء_نوع` | `graphene.types.base.BaseType.create_type` | دالة |
| `غرافين_أنواع_اتحاد_اتحاد` | `graphene.types.union.Union` | دالة |
| `غرافين_أنواع_اتحاد_اتحاد_جلب_نوع` | `graphene.types.union.Union.get_type` | دالة |
| `غرافين_أنواع_اتحاد_اتحاد_خيارات` | `graphene.types.union.UnionOptions` | دالة |
| `غرافين_أنواع_اتحاد_اتحاد_ريسولف_نوع` | `graphene.types.union.Union.resolve_type` | دالة |
| `غرافين_أنواع_ارجومينت_إلى_ارجومينتس` | `graphene.types.argument.to_arguments` | دالة |
| `غرافين_أنواع_ارجومينت_ارجومينت` | `graphene.types.argument.Argument` | دالة |
| `غرافين_أنواع_تاريخ_ووقت_تاريخ` | `graphene.types.datetime.Date` | دالة |
| `غرافين_أنواع_تاريخ_ووقت_تاريخ_بارس_قيمة` | `graphene.types.datetime.Date.parse_value` | دالة |
| `غرافين_أنواع_تاريخ_ووقت_تاريخ_بارس_ليتيرال` | `graphene.types.datetime.Date.parse_literal` | دالة |
| `غرافين_أنواع_تاريخ_ووقت_تاريخ_سيرياليز` | `graphene.types.datetime.Date.serialize` | دالة |
| `غرافين_أنواع_تاريخ_ووقت_تاريخ_وقت` | `graphene.types.datetime.DateTime` | دالة |
| `غرافين_أنواع_تاريخ_ووقت_تاريخ_وقت_بارس_قيمة` | `graphene.types.datetime.DateTime.parse_value` | دالة |
| `غرافين_أنواع_تاريخ_ووقت_تاريخ_وقت_بارس_ليتيرال` | `graphene.types.datetime.DateTime.parse_literal` | دالة |
| `غرافين_أنواع_تاريخ_ووقت_تاريخ_وقت_سيرياليز` | `graphene.types.datetime.DateTime.serialize` | دالة |
| `غرافين_أنواع_تاريخ_ووقت_وقت` | `graphene.types.datetime.Time` | دالة |
| `غرافين_أنواع_تاريخ_ووقت_وقت_بارس_قيمة` | `graphene.types.datetime.Time.parse_value` | دالة |
| `غرافين_أنواع_تاريخ_ووقت_وقت_بارس_ليتيرال` | `graphene.types.datetime.Time.parse_literal` | دالة |
| `غرافين_أنواع_تاريخ_ووقت_وقت_سيرياليز` | `graphene.types.datetime.Time.serialize` | دالة |
| `غرافين_أنواع_جسون_JSON_نص` | `graphene.types.json.JSONString` | دالة |
| `غرافين_أنواع_جسون_JSON_نص_بارس_قيمة` | `graphene.types.json.JSONString.parse_value` | دالة |
| `غرافين_أنواع_جسون_JSON_نص_بارس_ليتيرال` | `graphene.types.json.JSONString.parse_literal` | دالة |
| `غرافين_أنواع_جسون_JSON_نص_سيرياليز` | `graphene.types.json.JSONString.serialize` | دالة |
| `غرافين_أنواع_جينيريك_جينيريك_سكالار` | `graphene.types.generic.GenericScalar` | دالة |
| `غرافين_أنواع_جينيريك_جينيريك_سكالار_بارس_ليتيرال` | `graphene.types.generic.GenericScalar.parse_literal` | دالة |
| `غرافين_أنواع_جينيريك_جينيريك_سكالار_يدينتيتي` | `graphene.types.generic.GenericScalar.identity` | دالة |
| `غرافين_أنواع_ديسيمال_ديسيمال` | `graphene.types.decimal.Decimal` | دالة |
| `غرافين_أنواع_ديسيمال_ديسيمال_بارس_قيمة` | `graphene.types.decimal.Decimal.parse_value` | دالة |
| `غرافين_أنواع_ديسيمال_ديسيمال_بارس_ليتيرال` | `graphene.types.decimal.Decimal.parse_literal` | دالة |
| `غرافين_أنواع_ديسيمال_ديسيمال_سيرياليز` | `graphene.types.decimal.Decimal.serialize` | دالة |
| `غرافين_أنواع_ديفينيتيونس_جرافين_اتحاد_نوع` | `graphene.types.definitions.GrapheneUnionType` | دالة |
| `غرافين_أنواع_ديفينيتيونس_جرافين_جراف_QL_نوع` | `graphene.types.definitions.GrapheneGraphQLType` | دالة |
| `غرافين_أنواع_ديفينيتيونس_جرافين_سكالار_نوع` | `graphene.types.definitions.GrapheneScalarType` | دالة |
| `غرافين_أنواع_ديفينيتيونس_جرافين_وبجيكت_نوع` | `graphene.types.definitions.GrapheneObjectType` | دالة |
| `غرافين_أنواع_ديفينيتيونس_جرافين_ينبوت_وبجيكت_نوع` | `graphene.types.definitions.GrapheneInputObjectType` | دالة |
| `غرافين_أنواع_ديفينيتيونس_جرافين_ينتيرفاك_نوع` | `graphene.types.definitions.GrapheneInterfaceType` | دالة |
| `غرافين_أنواع_ديفينيتيونس_جرافين_ينوم_نوع` | `graphene.types.definitions.GrapheneEnumType` | دالة |
| `غرافين_أنواع_ديفينيتيونس_جرافين_ينوم_نوع_سيرياليز` | `graphene.types.definitions.GrapheneEnumType.serialize` | دالة |
| `غرافين_أنواع_ديناميك_ديناميك` | `graphene.types.dynamic.Dynamic` | دالة |
| `غرافين_أنواع_ديناميك_ديناميك_جلب_نوع` | `graphene.types.dynamic.Dynamic.get_type` | دالة |
| `غرافين_أنواع_ريسولفير_اتر_ريسولفير` | `graphene.types.resolver.attr_resolver` | دالة |
| `غرافين_أنواع_ريسولفير_جلب_افتراضي_ريسولفير` | `graphene.types.resolver.get_default_resolver` | دالة |
| `غرافين_أنواع_ريسولفير_ضبط_افتراضي_ريسولفير` | `graphene.types.resolver.set_default_resolver` | دالة |
| `غرافين_أنواع_ريسولفير_قاموس_ريسولفير` | `graphene.types.resolver.dict_resolver` | دالة |
| `غرافين_أنواع_ريسولفير_قاموس_ور_اتر_ريسولفير` | `graphene.types.resolver.dict_or_attr_resolver` | دالة |
| `غرافين_أنواع_ستروكتوريس_ستروكتور` | `graphene.types.structures.Structure` | دالة |
| `غرافين_أنواع_ستروكتوريس_ستروكتور_جلب_نوع` | `graphene.types.structures.Structure.get_type` | دالة |
| `غرافين_أنواع_ستروكتوريس_قائمة` | `graphene.types.structures.List` | دالة |
| `غرافين_أنواع_ستروكتوريس_نون_نول` | `graphene.types.structures.NonNull` | دالة |
| `غرافين_أنواع_ستشيما_اسيرت_فاليد_روت_نوع` | `graphene.types.schema.assert_valid_root_type` | دالة |
| `غرافين_أنواع_ستشيما_ستشيما` | `graphene.types.schema.Schema` | دالة |
| `غرافين_أنواع_ستشيما_ستشيما_سوبسكريب` | `graphene.types.schema.Schema.subscribe` | دالة |
| `غرافين_أنواع_ستشيما_ستشيما_كسول` | `graphene.types.schema.Schema.lazy` | دالة |
| `غرافين_أنواع_ستشيما_ستشيما_يكسيكوت` | `graphene.types.schema.Schema.execute` | دالة |
| `غرافين_أنواع_ستشيما_ستشيما_يكسيكوت_اسينك` | `graphene.types.schema.Schema.execute_async` | دالة |
| `غرافين_أنواع_ستشيما_ستشيما_ينتروسبيكت` | `graphene.types.schema.Schema.introspect` | دالة |
| `غرافين_أنواع_ستشيما_نورماليز_يكسيكوت_كوارجس` | `graphene.types.schema.normalize_execute_kwargs` | دالة |
| `غرافين_أنواع_ستشيما_نوع_طبّق` | `graphene.types.schema.TypeMap` | دالة |
| `غرافين_أنواع_ستشيما_نوع_طبّق_أضف_نوع` | `graphene.types.schema.TypeMap.add_type` | دالة |
| `غرافين_أنواع_ستشيما_نوع_طبّق_إنشاء_سكالار` | `graphene.types.schema.TypeMap.create_scalar` | دالة |
| `غرافين_أنواع_ستشيما_نوع_طبّق_إنشاء_فيلدس_فور_نوع` | `graphene.types.schema.TypeMap.create_fields_for_type` | دالة |
| `غرافين_أنواع_ستشيما_نوع_طبّق_إنشاء_وبجيكتيب` | `graphene.types.schema.TypeMap.create_objecttype` | دالة |
| `غرافين_أنواع_ستشيما_نوع_طبّق_إنشاء_ينبوتوبجيكتيب` | `graphene.types.schema.TypeMap.create_inputobjecttype` | دالة |
| `غرافين_أنواع_ستشيما_نوع_طبّق_إنشاء_ينتيرفاك` | `graphene.types.schema.TypeMap.create_interface` | دالة |
| `غرافين_أنواع_ستشيما_نوع_طبّق_إنشاء_ينوم` | `graphene.types.schema.TypeMap.create_enum` | دالة |
| `غرافين_أنواع_ستشيما_نوع_طبّق_جلب_اسم` | `graphene.types.schema.TypeMap.get_name` | دالة |
| `غرافين_أنواع_ستشيما_نوع_طبّق_جلب_فونكتيون_فور_نوع` | `graphene.types.schema.TypeMap.get_function_for_type` | دالة |
| `غرافين_أنواع_ستشيما_نوع_طبّق_ريسولف_نوع` | `graphene.types.schema.TypeMap.resolve_type` | دالة |
| `غرافين_أنواع_ستشيما_نوع_طبّق_كونستروكت_اتحاد` | `graphene.types.schema.TypeMap.construct_union` | دالة |
| `غرافين_أنواع_ستشيما_يدينتيتي_ريسولف` | `graphene.types.schema.identity_resolve` | دالة |
| `غرافين_أنواع_ستشيما_يس_جرافين_نوع` | `graphene.types.schema.is_graphene_type` | دالة |
| `غرافين_أنواع_ستشيما_يس_نوع_من_فروم_بوسيبل_أنواع` | `graphene.types.schema.is_type_of_from_possible_types` | دالة |
| `غرافين_أنواع_سكالارس_ID` | `graphene.types.scalars.ID` | دالة |
| `غرافين_أنواع_سكالارس_ID_بارس_ليتيرال` | `graphene.types.scalars.ID.parse_literal` | دالة |
| `غرافين_أنواع_سكالارس_بولين` | `graphene.types.scalars.Boolean` | دالة |
| `غرافين_أنواع_سكالارس_بولين_بارس_ليتيرال` | `graphene.types.scalars.Boolean.parse_literal` | دالة |
| `غرافين_أنواع_سكالارس_بيج_صحيح` | `graphene.types.scalars.BigInt` | دالة |
| `غرافين_أنواع_سكالارس_بيج_صحيح_بارس_ليتيرال` | `graphene.types.scalars.BigInt.parse_literal` | دالة |
| `غرافين_أنواع_سكالارس_بيج_صحيح_كويرك_صحيح` | `graphene.types.scalars.BigInt.coerce_int` | دالة |
| `غرافين_أنواع_سكالارس_سكالار` | `graphene.types.scalars.Scalar` | دالة |
| `غرافين_أنواع_سكالارس_سكالار_جلب_نوع` | `graphene.types.scalars.Scalar.get_type` | دالة |
| `غرافين_أنواع_سكالارس_سكالار_خيارات` | `graphene.types.scalars.ScalarOptions` | دالة |
| `غرافين_أنواع_سكالارس_صحيح` | `graphene.types.scalars.Int` | دالة |
| `غرافين_أنواع_سكالارس_صحيح_بارس_ليتيرال` | `graphene.types.scalars.Int.parse_literal` | دالة |
| `غرافين_أنواع_سكالارس_صحيح_كويرك_صحيح` | `graphene.types.scalars.Int.coerce_int` | دالة |
| `غرافين_أنواع_سكالارس_عشري` | `graphene.types.scalars.Float` | دالة |
| `غرافين_أنواع_سكالارس_عشري_بارس_ليتيرال` | `graphene.types.scalars.Float.parse_literal` | دالة |
| `غرافين_أنواع_سكالارس_عشري_كويرك_عشري` | `graphene.types.scalars.Float.coerce_float` | دالة |
| `غرافين_أنواع_سكالارس_نص` | `graphene.types.scalars.String` | دالة |
| `غرافين_أنواع_سكالارس_نص_بارس_ليتيرال` | `graphene.types.scalars.String.parse_literal` | دالة |
| `غرافين_أنواع_سكالارس_نص_كويرك_نص` | `graphene.types.scalars.String.coerce_string` | دالة |
| `غرافين_أنواع_فيلد_ساورك_ريسولفير` | `graphene.types.field.source_resolver` | دالة |
| `غرافين_أنواع_فيلد_فيلد` | `graphene.types.field.Field` | دالة |
| `غرافين_أنواع_فيلد_فيلد_وراب_ريسولف` | `graphene.types.field.Field.wrap_resolve` | دالة |
| `غرافين_أنواع_فيلد_فيلد_وراب_سوبسكريب` | `graphene.types.field.Field.wrap_subscribe` | دالة |
| `غرافين_أنواع_كونتيكست_كونتيكست` | `graphene.types.context.Context` | دالة |
| `غرافين_أنواع_ماونتيدتيب_ماونتيد_نوع` | `graphene.types.mountedtype.MountedType` | دالة |
| `غرافين_أنواع_ماونتيدتيب_ماونتيد_نوع_ماونتيد` | `graphene.types.mountedtype.MountedType.mounted` | دالة |
| `غرافين_أنواع_موتاتيون_موتاتيون` | `graphene.types.mutation.Mutation` | دالة |
| `غرافين_أنواع_موتاتيون_موتاتيون_خيارات` | `graphene.types.mutation.MutationOptions` | دالة |
| `غرافين_أنواع_موتاتيون_موتاتيون_فيلد` | `graphene.types.mutation.Mutation.Field` | دالة |
| `غرافين_أنواع_وبجيكتيب_وبجيكت_نوع` | `graphene.types.objecttype.ObjectType` | دالة |
| `غرافين_أنواع_وبجيكتيب_وبجيكت_نوع_خيارات` | `graphene.types.objecttype.ObjectTypeOptions` | دالة |
| `غرافين_أنواع_وبجيكتيب_وبجيكت_نوع_ميتا` | `graphene.types.objecttype.ObjectTypeMeta` | دالة |
| `غرافين_أنواع_وتيلس_جلب_فيلد_اس` | `graphene.types.utils.get_field_as` | دالة |
| `غرافين_أنواع_وتيلس_جلب_نوع` | `graphene.types.utils.get_type` | دالة |
| `غرافين_أنواع_وتيلس_جلب_ونديرلينج_نوع` | `graphene.types.utils.get_underlying_type` | دالة |
| `غرافين_أنواع_وتيلس_يانك_فيلدس_فروم_اترس` | `graphene.types.utils.yank_fields_from_attrs` | دالة |
| `غرافين_أنواع_ونماونتيدتيب_ونماونتيد_نوع` | `graphene.types.unmountedtype.UnmountedType` | دالة |
| `غرافين_أنواع_ونماونتيدتيب_ونماونتيد_نوع_ارجومينت` | `graphene.types.unmountedtype.UnmountedType.Argument` | دالة |
| `غرافين_أنواع_ونماونتيدتيب_ونماونتيد_نوع_جلب_نوع` | `graphene.types.unmountedtype.UnmountedType.get_type` | دالة |
| `غرافين_أنواع_ونماونتيدتيب_ونماونتيد_نوع_فيلد` | `graphene.types.unmountedtype.UnmountedType.Field` | دالة |
| `غرافين_أنواع_ونماونتيدتيب_ونماونتيد_نوع_ماونت_اس` | `graphene.types.unmountedtype.UnmountedType.mount_as` | دالة |
| `غرافين_أنواع_ونماونتيدتيب_ونماونتيد_نوع_ينبوت_فيلد` | `graphene.types.unmountedtype.UnmountedType.InputField` | دالة |
| `غرافين_أنواع_ويد_UUID` | `graphene.types.uuid.UUID` | دالة |
| `غرافين_أنواع_ويد_UUID_بارس_قيمة` | `graphene.types.uuid.UUID.parse_value` | دالة |
| `غرافين_أنواع_ويد_UUID_بارس_ليتيرال` | `graphene.types.uuid.UUID.parse_literal` | دالة |
| `غرافين_أنواع_ويد_UUID_سيرياليز` | `graphene.types.uuid.UUID.serialize` | دالة |
| `غرافين_أنواع_ينبوتفيلد_ينبوت_فيلد` | `graphene.types.inputfield.InputField` | دالة |
| `غرافين_أنواع_ينبوتوبجيكتيب_ضبط_ينبوت_وبجيكت_نوع_افتراضي_قيمة` | `graphene.types.inputobjecttype.set_input_object_type_default_value` | دالة |
| `غرافين_أنواع_ينبوتوبجيكتيب_ينبوت_وبجيكت_نوع` | `graphene.types.inputobjecttype.InputObjectType` | دالة |
| `غرافين_أنواع_ينبوتوبجيكتيب_ينبوت_وبجيكت_نوع_جلب_نوع` | `graphene.types.inputobjecttype.InputObjectType.get_type` | دالة |
| `غرافين_أنواع_ينبوتوبجيكتيب_ينبوت_وبجيكت_نوع_خيارات` | `graphene.types.inputobjecttype.InputObjectTypeOptions` | دالة |
| `غرافين_أنواع_ينبوتوبجيكتيب_ينبوت_وبجيكت_نوع_كونتينير` | `graphene.types.inputobjecttype.InputObjectTypeContainer` | دالة |
| `غرافين_أنواع_ينتيرفاك_ينتيرفاك` | `graphene.types.interface.Interface` | دالة |
| `غرافين_أنواع_ينتيرفاك_ينتيرفاك_خيارات` | `graphene.types.interface.InterfaceOptions` | دالة |
| `غرافين_أنواع_ينتيرفاك_ينتيرفاك_ريسولف_نوع` | `graphene.types.interface.Interface.resolve_type` | دالة |
| `غرافين_أنواع_ينوم_هاش_ينوم` | `graphene.types.enum.hash_enum` | دالة |
| `غرافين_أنواع_ينوم_يق_ينوم` | `graphene.types.enum.eq_enum` | دالة |
| `غرافين_أنواع_ينوم_ينوم` | `graphene.types.enum.Enum` | دالة |
| `غرافين_أنواع_ينوم_ينوم_جلب_نوع` | `graphene.types.enum.Enum.get_type` | دالة |
| `غرافين_أنواع_ينوم_ينوم_خيارات` | `graphene.types.enum.EnumOptions` | دالة |
| `غرافين_أنواع_ينوم_ينوم_ميتا` | `graphene.types.enum.EnumMeta` | دالة |
| `غرافين_أنواع_ينوم_ينوم_ميتا_جلب` | `graphene.types.enum.EnumMeta.get` | دالة |
| `غرافين_أنواع_ينوم_ينوم_ميتا_فروم_ينوم` | `graphene.types.enum.EnumMeta.from_enum` | دالة |
| `غرافين_بيوتيلس_فيرسيون_جلب_جيت_تشانجيسيت` | `graphene.pyutils.version.get_git_changeset` | دالة |
| `غرافين_بيوتيلس_فيرسيون_جلب_دوكس_فيرسيون` | `graphene.pyutils.version.get_docs_version` | دالة |
| `غرافين_بيوتيلس_فيرسيون_جلب_فيرسيون` | `graphene.pyutils.version.get_version` | دالة |
| `غرافين_بيوتيلس_فيرسيون_جلب_كومبليت_فيرسيون` | `graphene.pyutils.version.get_complete_version` | دالة |
| `غرافين_بيوتيلس_فيرسيون_جلب_مين_فيرسيون` | `graphene.pyutils.version.get_main_version` | دالة |
| `غرافين_ريلي_كونيكتيون_باج_معلومات` | `graphene.relay.connection.PageInfo` | دالة |
| `غرافين_ريلي_كونيكتيون_باج_معلومات_ادابتير` | `graphene.relay.connection.page_info_adapter` | دالة |
| `غرافين_ريلي_كونيكتيون_جلب_يدج_كلاس` | `graphene.relay.connection.get_edge_class` | دالة |
| `غرافين_ريلي_كونيكتيون_كونيكتيون` | `graphene.relay.connection.Connection` | دالة |
| `غرافين_ريلي_كونيكتيون_كونيكتيون_ادابتير` | `graphene.relay.connection.connection_adapter` | دالة |
| `غرافين_ريلي_كونيكتيون_كونيكتيون_خيارات` | `graphene.relay.connection.ConnectionOptions` | دالة |
| `غرافين_ريلي_كونيكتيون_يتيرابل_كونيكتيون_فيلد` | `graphene.relay.connection.IterableConnectionField` | دالة |
| `غرافين_ريلي_كونيكتيون_يتيرابل_كونيكتيون_فيلد_ريسولف_كونيكتيون` | `graphene.relay.connection.IterableConnectionField.resolve_connection` | دالة |
| `غرافين_ريلي_كونيكتيون_يتيرابل_كونيكتيون_فيلد_كونيكتيون_ريسولفير` | `graphene.relay.connection.IterableConnectionField.connection_resolver` | دالة |
| `غرافين_ريلي_كونيكتيون_يتيرابل_كونيكتيون_فيلد_وراب_ريسولف` | `graphene.relay.connection.IterableConnectionField.wrap_resolve` | دالة |
| `غرافين_ريلي_موتاتيون_كلينت_ID_موتاتيون` | `graphene.relay.mutation.ClientIDMutation` | دالة |
| `غرافين_ريلي_موتاتيون_كلينت_ID_موتاتيون_موتات` | `graphene.relay.mutation.ClientIDMutation.mutate` | دالة |
| `غرافين_ريلي_نود_جلوبال_ID` | `graphene.relay.node.GlobalID` | دالة |
| `غرافين_ريلي_نود_جلوبال_ID_وراب_ريسولف` | `graphene.relay.node.GlobalID.wrap_resolve` | دالة |
| `غرافين_ريلي_نود_جلوبال_ID_يد_ريسولفير` | `graphene.relay.node.GlobalID.id_resolver` | دالة |
| `غرافين_ريلي_نود_مجرد_نود` | `graphene.relay.node.AbstractNode` | دالة |
| `غرافين_ريلي_نود_مجرد_نود_ريسولف_جلوبال_يد` | `graphene.relay.node.AbstractNode.resolve_global_id` | دالة |
| `غرافين_ريلي_نود_نود` | `graphene.relay.node.Node` | دالة |
| `غرافين_ريلي_نود_نود_إلى_جلوبال_يد` | `graphene.relay.node.Node.to_global_id` | دالة |
| `غرافين_ريلي_نود_نود_جلب_نود_فروم_جلوبال_يد` | `graphene.relay.node.Node.get_node_from_global_id` | دالة |
| `غرافين_ريلي_نود_نود_فيلد` | `graphene.relay.node.Node.Field` | دالة |
| `غرافين_ريلي_نود_نود_فيلد_2` | `graphene.relay.node.NodeField` | دالة |
| `غرافين_ريلي_نود_نود_فيلد_وراب_ريسولف` | `graphene.relay.node.NodeField.wrap_resolve` | دالة |
| `غرافين_ريلي_نود_نود_نود_ريسولفير` | `graphene.relay.node.Node.node_resolver` | دالة |
| `غرافين_ريلي_نود_يس_نود` | `graphene.relay.node.is_node` | دالة |
| `غرافين_ريلي_يد_نوع_UUID_جلوبال_ID_نوع` | `graphene.relay.id_type.UUIDGlobalIDType` | دالة |
| `غرافين_ريلي_يد_نوع_UUID_جلوبال_ID_نوع_إلى_جلوبال_يد` | `graphene.relay.id_type.UUIDGlobalIDType.to_global_id` | دالة |
| `غرافين_ريلي_يد_نوع_UUID_جلوبال_ID_نوع_ريسولف_جلوبال_يد` | `graphene.relay.id_type.UUIDGlobalIDType.resolve_global_id` | دالة |
| `غرافين_ريلي_يد_نوع_أساس_جلوبال_ID_نوع` | `graphene.relay.id_type.BaseGlobalIDType` | دالة |
| `غرافين_ريلي_يد_نوع_أساس_جلوبال_ID_نوع_إلى_جلوبال_يد` | `graphene.relay.id_type.BaseGlobalIDType.to_global_id` | دالة |
| `غرافين_ريلي_يد_نوع_أساس_جلوبال_ID_نوع_ريسولف_جلوبال_يد` | `graphene.relay.id_type.BaseGlobalIDType.resolve_global_id` | دالة |
| `غرافين_ريلي_يد_نوع_افتراضي_جلوبال_ID_نوع` | `graphene.relay.id_type.DefaultGlobalIDType` | دالة |
| `غرافين_ريلي_يد_نوع_افتراضي_جلوبال_ID_نوع_إلى_جلوبال_يد` | `graphene.relay.id_type.DefaultGlobalIDType.to_global_id` | دالة |
| `غرافين_ريلي_يد_نوع_افتراضي_جلوبال_ID_نوع_ريسولف_جلوبال_يد` | `graphene.relay.id_type.DefaultGlobalIDType.resolve_global_id` | دالة |
| `غرافين_ريلي_يد_نوع_سيمبل_جلوبال_ID_نوع` | `graphene.relay.id_type.SimpleGlobalIDType` | دالة |
| `غرافين_ريلي_يد_نوع_سيمبل_جلوبال_ID_نوع_إلى_جلوبال_يد` | `graphene.relay.id_type.SimpleGlobalIDType.to_global_id` | دالة |
| `غرافين_ريلي_يد_نوع_سيمبل_جلوبال_ID_نوع_ريسولف_جلوبال_يد` | `graphene.relay.id_type.SimpleGlobalIDType.resolve_global_id` | دالة |
| `غرافين_فاليداتيون_ديبث_حد_جلب_فراجمينتس` | `graphene.validation.depth_limit.get_fragments` | دالة |
| `غرافين_فاليداتيون_ديبث_حد_جلب_كويريس_اند_موتاتيونس` | `graphene.validation.depth_limit.get_queries_and_mutations` | دالة |
| `غرافين_فاليداتيون_ديبث_حد_ديبث_حد_فاليداتور` | `graphene.validation.depth_limit.depth_limit_validator` | دالة |
| `غرافين_فاليداتيون_ديبث_حد_ديتيرمين_ديبث` | `graphene.validation.depth_limit.determine_depth` | دالة |
| `غرافين_فاليداتيون_ديبث_حد_يس_يجنوريد` | `graphene.validation.depth_limit.is_ignored` | دالة |
| `غرافين_فاليداتيون_ديسابل_ينتروسبيكتيون_ديسابل_ينتروسبيكتيون` | `graphene.validation.disable_introspection.DisableIntrospection` | دالة |
| `غرافين_فاليداتيون_ديسابل_ينتروسبيكتيون_ديسابل_ينتروسبيكتيون_ينتير_فيلد` | `graphene.validation.disable_introspection.DisableIntrospection.enter_field` | دالة |
| `غرافين_وتيلس_بروبس_بروبس` | `graphene.utils.props.props` | دالة |
| `غرافين_وتيلس_تريم_دوكسترينج_تريم_دوكسترينج` | `graphene.utils.trim_docstring.trim_docstring` | دالة |
| `غرافين_وتيلس_ثينابليس_اويت_اند_يكسيكوت` | `graphene.utils.thenables.await_and_execute` | دالة |
| `غرافين_وتيلس_ثينابليس_ميب_ثينابل` | `graphene.utils.thenables.maybe_thenable` | دالة |
| `غرافين_وتيلس_جلب_ونباوند_فونكتيون_جلب_ونباوند_فونكتيون` | `graphene.utils.get_unbound_function.get_unbound_function` | دالة |
| `غرافين_وتيلس_داتالودير_بيانات_لودير` | `graphene.utils.dataloader.DataLoader` | دالة |
| `غرافين_وتيلس_داتالودير_بيانات_لودير_امسح` | `graphene.utils.dataloader.DataLoader.clear` | دالة |
| `غرافين_وتيلس_داتالودير_بيانات_لودير_امسح_كل` | `graphene.utils.dataloader.DataLoader.clear_all` | دالة |
| `غرافين_وتيلس_داتالودير_بيانات_لودير_بريم` | `graphene.utils.dataloader.DataLoader.prime` | دالة |
| `غرافين_وتيلس_داتالودير_بيانات_لودير_حمّل` | `graphene.utils.dataloader.DataLoader.load` | دالة |
| `غرافين_وتيلس_داتالودير_بيانات_لودير_حمّل_كثير` | `graphene.utils.dataloader.DataLoader.load_many` | دالة |
| `غرافين_وتيلس_داتالودير_بيانات_لودير_دو_ريسولف_ريجيكت` | `graphene.utils.dataloader.DataLoader.do_resolve_reject` | دالة |
| `غرافين_وتيلس_داتالودير_جلب_تشونكس` | `graphene.utils.dataloader.get_chunks` | دالة |
| `غرافين_وتيلس_داتالودير_ديسباتش_كويوي` | `graphene.utils.dataloader.dispatch_queue` | دالة |
| `غرافين_وتيلس_داتالودير_ديسباتش_كويوي_باتش` | `graphene.utils.dataloader.dispatch_queue_batch` | دالة |
| `غرافين_وتيلس_داتالودير_فيليد_ديسباتش` | `graphene.utils.dataloader.failed_dispatch` | دالة |
| `غرافين_وتيلس_داتالودير_لودير` | `graphene.utils.dataloader.Loader` | دالة |
| `غرافين_وتيلس_داتالودير_يسكوراوتينيفونكتيونوربارتيال` | `graphene.utils.dataloader.iscoroutinefunctionorpartial` | دالة |
| `غرافين_وتيلس_داتالودير_ينكويوي_بوست_فوتور_جوب` | `graphene.utils.dataloader.enqueue_post_future_job` | دالة |
| `غرافين_وتيلس_ديبريكاتيد_وارن_ديبريكاتيون` | `graphene.utils.deprecated.warn_deprecation` | دالة |
| `غرافين_وتيلس_ديدوبليكاتور_ديفلات` | `graphene.utils.deduplicator.deflate` | دالة |
| `غرافين_وتيلس_ريسولف_فقط_ارجس_ريسولف_فقط_ارجس` | `graphene.utils.resolve_only_args.resolve_only_args` | دالة |
| `غرافين_وتيلس_سوبكلاس_ويث_ميتا_سوبكلاس_ويث_ميتا` | `graphene.utils.subclass_with_meta.SubclassWithMeta` | دالة |
| `غرافين_وتيلس_سوبكلاس_ويث_ميتا_سوبكلاس_ويث_ميتا_ميتا` | `graphene.utils.subclass_with_meta.SubclassWithMeta_Meta` | دالة |
| `غرافين_وتيلس_كرونتش_أدرج` | `graphene.utils.crunch.insert` | دالة |
| `غرافين_وتيلس_كرونتش_إلى_مفتاح` | `graphene.utils.crunch.to_key` | دالة |
| `غرافين_وتيلس_كرونتش_سطّح` | `graphene.utils.crunch.flatten` | دالة |
| `غرافين_وتيلس_كرونتش_كرونتش` | `graphene.utils.crunch.crunch` | دالة |
| `غرافين_وتيلس_مودول_لودينج_كسول_يمبورت` | `graphene.utils.module_loading.lazy_import` | دالة |
| `غرافين_وتيلس_مودول_لودينج_يمبورت_نص` | `graphene.utils.module_loading.import_string` | دالة |
| `غرافين_وتيلس_نص_كونفيرتيرس_إلى_سناك_كاس` | `graphene.utils.str_converters.to_snake_case` | دالة |
| `غرافين_وتيلس_نص_كونفيرتيرس_إلى_كاميل_كاس` | `graphene.utils.str_converters.to_camel_case` | دالة |
| `غرافين_وتيلس_ورديريدتيب_ورديريد_نوع` | `graphene.utils.orderedtype.OrderedType` | دالة |
| `غرافين_وتيلس_ورديريدتيب_ورديريد_نوع_جين_كاونتير` | `graphene.utils.orderedtype.OrderedType.gen_counter` | دالة |
| `غرافين_وتيلس_ورديريدتيب_ورديريد_نوع_ريسيت_كاونتير` | `graphene.utils.orderedtype.OrderedType.reset_counter` | دالة |
| `غرافين_وتيلس_يس_ينتروسبيكتيون_مفتاح_يس_ينتروسبيكتيون_مفتاح` | `graphene.utils.is_introspection_key.is_introspection_key` | دالة |
| `غرافين_أنواع_اتحاد_TYPE_تشيكينج` | `graphene.types.union.TYPE_CHECKING` | ثابت |
| `غرافين_أنواع_جينيريك_MAX_INT` | `graphene.types.generic.MAX_INT` | ثابت |
| `غرافين_أنواع_جينيريك_MIN_INT` | `graphene.types.generic.MIN_INT` | ثابت |
| `غرافين_أنواع_سكالارس_MAX_INT` | `graphene.types.scalars.MAX_INT` | ثابت |
| `غرافين_أنواع_سكالارس_MIN_INT` | `graphene.types.scalars.MIN_INT` | ثابت |
| `غرافين_أنواع_موتاتيون_TYPE_تشيكينج` | `graphene.types.mutation.TYPE_CHECKING` | ثابت |
| `غرافين_أنواع_وبجيكتيب_TYPE_تشيكينج` | `graphene.types.objecttype.TYPE_CHECKING` | ثابت |
| `غرافين_أنواع_ينبوتوبجيكتيب_TYPE_تشيكينج` | `graphene.types.inputobjecttype.TYPE_CHECKING` | ثابت |
| `غرافين_أنواع_ينتيرفاك_TYPE_تشيكينج` | `graphene.types.interface.TYPE_CHECKING` | ثابت |
