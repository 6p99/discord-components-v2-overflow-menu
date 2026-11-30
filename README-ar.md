# Discord Components V2: Overflow Menu

قائمة **Overflow Menu** هي قائمة صغيرة تظهر عادةً من زر `⋯`. فكرتها بسيطة: بدل ما تعرض كل الأزرار داخل الرسالة، تخلي الإجراءات الإضافية داخل قائمة واحدة، وتبقي الأشياء المهمة ظاهرة.

هذا شرح للمكوّنين الجدد وطريقة استخدامهما مع أمثلة.

> **الحالة:** المكوّنان مصنّفان حاليًا كميزة Preview / Unstable في `discord-api-types`. قبل استخدامهما في بوت فعلي، تأكد من آخر تحديثات Discord ومن أن المكتبة التي تستخدمها تدعمهما.

## ما المكوّنان؟

| المكوّن | النوع | وظيفته |
|---|---:|---|
| `OVERFLOW_MENU` | `25` | ينشئ قائمة `⋯` ويحتوي على مجموعات الخيارات. |
| `MENU_ACTION_ITEM` | `26` | يمثل خيارًا واحدًا داخل القائمة. |

القائمة تحتوي على `groups`، وكل مجموعة تحتوي على عناصر من نوع `MENU_ACTION_ITEM`.

## أين يمكن وضع القائمة؟

يمكن وضع `OVERFLOW_MENU` في مكانين:

- `SECTION.accessory`: بجانب النص داخل الـ Section.
- `ACTION_ROW.components`: داخل صف الأزرار والإجراءات.

ويجب أن تكون الرسالة مفعّلًا فيها علم Components V2:

```json
{
  "flags": 32768
}
```

القيمة `32768` هي قيمة `IS_COMPONENTS_V2`. عند استخدامه، ابنِ محتوى الرسالة بمكوّنات V2 بدل الاعتماد على `content` و`embeds` بالطريقة القديمة. كذلك لا يمكن إزالة هذا العلم من الرسالة بعد إرسالها.

## شكل القائمة

الحقل الأساسي في القائمة هو `groups`. كل مجموعة يمكن أن تحتوي على اسم `label` ومصفوفة `components`.

```json
{
  "type": 25,
  "groups": [
    {
      "label": "Actions",
      "components": [
        {
          "type": 26,
          "label": "Edit",
          "style": 1,
          "custom_id": "item:edit"
        }
      ]
    }
  ]
}
```

الحقل `id` اختياري، ويُستخدم لتعريف المكوّن داخل الرسالة. لا تخلطه مع `custom_id`؛ لكل واحد وظيفة مختلفة.

## أنواع الخيارات

كل `MENU_ACTION_ITEM` يستخدم `type: 26`، وله ثلاثة أنماط:

| النمط | القيمة | الاستخدام |
|---|---:|---|
| `Default` | `1` | إجراء عادي يتعامل معه البوت. |
| `Danger` | `2` | إجراء حساس مثل الحذف. |
| `Link` | `3` | يفتح رابطًا. |

### 1. إجراء عادي (Default)

استخدم `custom_id` مع `Default` و`Danger`. عند اختيار المستخدم لهذا العنصر، يصل Interaction إلى البوت.

```json
{
  "type": 26,
  "label": "View logs",
  "style": 1,
  "custom_id": "deployment:view-logs"
}
```

### 2. إجراء حساس (Danger)

هذا النمط يغيّر شكل الخيار ليبيّن أنه إجراء حساس. لكنه لا يفحص صلاحيات المستخدم ولا يطلب تأكيدًا تلقائيًا.

```json
{
  "type": 26,
  "label": "Delete deployment",
  "style": 2,
  "description": "This action cannot be undone.",
  "emoji": {
    "name": "🗑️"
  },
  "custom_id": "deployment:delete"
}
```

قبل تنفيذ الحذف أو أي إجراء حساس، افحص صلاحيات المستخدم داخل البوت.

### 3. رابط (Link)

استخدم `url` مع نمط `Link`. عند الضغط عليه يفتح الرابط مباشرة، ولا يصل Interaction إلى البوت.

```json
{
  "type": 26,
  "label": "Open dashboard",
  "style": 3,
  "url": "https://example.com/dashboard"
}
```

لا تستخدم `custom_id` مع عنصر Link؛ استخدم `url`.

## مثال كامل

في المثال التالي تظهر رسالة عن فشل عملية نشر، وبجانبها قائمة فيها إجراءات وروابط.

```json
{
  "flags": 32768,
  "components": [
    {
      "type": 9,
      "components": [
        {
          "type": 10,
          "content": "**Deploy #4821 failed**\nThe build step returned an error."
        }
      ],
      "accessory": {
        "type": 25,
        "groups": [
          {
            "label": "Actions",
            "components": [
              {
                "type": 26,
                "label": "Redeploy",
                "style": 1,
                "custom_id": "deploy:4821:retry"
              },
              {
                "type": 26,
                "label": "Cancel deployment",
                "style": 2,
                "custom_id": "deploy:4821:cancel"
              }
            ]
          },
          {
            "label": "Links",
            "components": [
              {
                "type": 26,
                "label": "View logs",
                "style": 3,
                "url": "https://example.com/deployments/4821/logs"
              }
            ]
          }
        ]
      }
    }
  ]
}
```

في المثال:

- `type: 9` يعني `SECTION`.
- `type: 10` يعني `TEXT_DISPLAY`.
- `type: 25` هو `OVERFLOW_MENU`.
- `type: 26` هو `MENU_ACTION_ITEM`.

عندما يختار المستخدم `Redeploy` أو `Cancel deployment`، يصل إلى البوت Interaction يحتوي على `custom_id`. أما `View logs` فيفتح الرابط مباشرة.

## كيف يتعامل البوت مع الاختيار؟

عند الضغط على خيار `Default` أو `Danger`، يستقبل البوت Message Component Interaction. أهم شيء تحتاجه هو `custom_id` لتعرف أي إجراء اختاره المستخدم.

مثال مبسّط على بيانات قد تصل إلى التطبيق:

```json
{
  "type": 3,
  "data": {
    "component_type": 26,
    "custom_id": "deploy:4821:retry"
  }
}
```

طريقة قراءة هذا التفاعل والرد عليه تختلف حسب المكتبة المستخدمة. وقد تحتاج للتعامل مع بيانات Interaction مباشرة إذا كانت المكتبة لم تضف دعمًا لهذه الميزة بعد.

**انتبه:** وجود `custom_id` لا يعني أن المستخدم يملك صلاحية تنفيذ الإجراء. افحص الصلاحيات والسيرفر والبيانات المستهدفة قبل التعديل أو الحذف.

## متى تكون مفيدة؟

تكون القائمة مفيدة عندما يكون عندك إجراء أو اثنان مهمان، وباقي الخيارات أقل استخدامًا. مثلًا:

- **Moderation:** عرض العضو، Timeout، Ban، أو فتح سجل الإشراف.
- **Tickets:** استلام التذكرة، تغيير اسمها، إضافة عضو، إغلاقها أو حذفها.
- **Reports:** تعيين البلاغ، مراجعته، رفضه أو فتح الأدلة.
- **Deployments:** إعادة المحاولة، الإلغاء، عرض السجلات أو فتح لوحة التحكم.

خلّي أهم إجراء ظاهرًا للمستخدم، وضع الخيارات الثانوية داخل القائمة. لا تخفِ كل شيء فيها؛ الهدف ترتيب الواجهة، وليس زيادة عدد الضغطات.

## ملاحظات سريعة

- `OVERFLOW_MENU` نوعه `25`، و`MENU_ACTION_ITEM` نوعه `26`.
- يمكن وضع القائمة داخل `SECTION.accessory` أو `ACTION_ROW.components`.
- الرسالة تحتاج إلى `IS_COMPONENTS_V2` وقيمته `32768`.
- `Default` و`Danger` يستخدمان `custom_id` ويرسلان Interaction.
- `Link` يستخدم `url` ويفتح الرابط مباشرة.
- `id` ليس هو `custom_id`.
- الميزة ما زالت Preview / Unstable، وقد يختلف دعمها من مكتبة إلى أخرى.

## المراجع

- [Discord Components Overview](https://docs.discord.com/developers/components/overview)
- [Discord Component Reference](https://docs.discord.com/developers/components/reference)
- [Discord: Receiving and Responding to Interactions](https://docs.discord.com/developers/interactions/receiving-and-responding)
- [`APIOverflowMenuComponent`](https://discord-api-types.dev/api/discord-api-types-v10/interface/APIOverflowMenuComponent)
- [`APIMenuActionItemComponentBase`](https://discord-api-types.dev/api/discord-api-types-v10/interface/APIMenuActionItemComponentBase)
- [`MenuActionItemStyle`](https://discord-api-types.dev/api/discord-api-types-v10/enum/MenuActionItemStyle)
