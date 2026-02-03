# JSON Schema-Based Dynamic Form Renderer for APISIX Dashboard

## Overview

This document describes the implementation of a dynamic form renderer that automatically generates forms from JSON Schema definitions for APISIX plugin configuration. 

Link to issue / feature request: https://www.mail-archive.com/dev%40apisix.apache.org/msg06293.html?utm_source=chatgpt.com 

https://cwiki.apache.org/confluence/display/COMDEV/GSoC+2026+Ideas+list#GSoC2026Ideaslist-JSONSchematoFormUIforAPISIXDashboard

## Architecture

### Component Hierarchy

```
SchemaForm (Main Entry Point)
├── FormProvider (react-hook-form context)
├── ajvResolver (Custom validation resolver)
└── SchemaFormField (Orchestrator)
    ├── OneOfRenderer (for oneOf patterns)
    ├── DependenciesRenderer (for conditional fields)
    ├── EnumRenderer (for enum values)
    ├── ObjectRenderer (for nested objects)
    │   └── SchemaFormField (recursive)
    ├── ArrayRenderer (for arrays)
    │   └── SchemaFormField (recursive)
    ├── StringRenderer → FormItemTextInput/Textarea/PasswordInput
    ├── NumberRenderer → FormItemNumberInput
    └── BooleanRenderer → FormItemSwitch
```

Some examples of how it can look like, and how I have played with the local development

![alt text](image.png)

```json
"policy": {
    "default": "local",
    "enum": [
        "local",
        "redis",
        "redis-cluster"
    ],
    "type": "string"
}
```

![alt text](image-1.png)


```json
"only_use_default_delay": {
    "type": "boolean",
    "default": false
},
```

## Key Components

### 1. SchemaForm Component

The main entry point that wraps the entire form with react-hook-form and AJV validation.

```typescript
import { SchemaForm } from '@/components/schema-form';

<SchemaForm
  schema={jsonSchema}
  value={formData}
  onChange={setFormData}
  readonly={false}
  validationMode="onSubmit"
/>
```

**Props**:
- `schema` - JSON Schema object defining form structure
- `value` - Current form values
- `onChange` - Callback when values change
- `onValidate` - Callback for validation errors
- `readonly` - Make all fields read-only
- `validationMode` - When to validate: 'onChange' | 'onBlur' | 'onSubmit'

### 2. AJV Resolver for validation

**Features**:
- Validates form data against JSON Schema
- Transforms AJV errors to react-hook-form compatible format
- User-friendly error messages

### 3. Widget Registry

Priority-based system for mapping JSON Schema types to Mantine components.

**Extensibility**:
```typescript
import { registerWidget } from '@/components/schema-form';

registerWidget({
  type: 'string',
  format: 'color',
  widget: ColorPickerWidget,
  priority: 100,
});
```

### 4. Complex Pattern Renderers

#### OneOfRenderer

`/renderers/OneOfRenderer.tsx`

Renders a Select dropdown to choose between schema variants, then dynamically renders the selected schema's fields.

**Example Schema**:
```json
"oneOf": [
    {
        "required": [
            "nodes"
        ]
    },
    {
        "required": [
            "service_name",
            "discovery_type"
        ]
    }
]
```
Another example possible,
```json
{
  "type": "object",
  "oneOf": [
    {
      "title": "API Key Auth",
      "properties": {
        "type": { "const": "api_key" },
        "api_key": { "type": "string" }
      }
    },
    {
      "title": "OAuth",
      "properties": {
        "type": { "const": "oauth" },
        "client_id": { "type": "string" },
        "client_secret": { "type": "string" }
      }
    }
  ]
}
```

#### DependenciesRenderer

**Location**: `src/components/schema-form/renderers/DependenciesRenderer.tsx`

Shows/hides fields based on dependencies defined in the schema.

**Example Schema**:
```json
"dependencies": {
    "body": {
        "not": {
            "required": [
                "filters"
            ]
        }
    },
    "filters": {
        "not": {
            "required": [
                "body"
            ]
        }
    }
}
```
1. (body dependency): "If the user provides a body, then the filters field is not allowed to be required (i.e., it must be absent)."

2.  (filters dependency): "If the user provides filters, then the body field is not allowed to be required (i.e., it must be absent)."

## Plugin Editor Integration

`PluginEditorDrawer.tsx`

### Features

1. **View Toggle** - SegmentedControl to switch between JSON and Form views
2. **localStorage Persistence** - Remembers user's view preference
3. **JSON View Default** - Less disruptive migration path
4. **Bidirectional Sync** - Values sync between both views
5. **Schema Validation** - Both views use the same validation

### Current Method

```typescript
export const FormItemEditor = <T extends FieldValues>(
  props: FormItemEditorProps<T>
) => {
  const { t } = useTranslation();
  //...
  const monacoErrorRef = useRef<string | null>(null);
  const enhancedControllerProps = useMemo(() => {
    return {
      ...controllerProps,
      rules: {
        ...controllerProps.rules,
        validate: (value: string) => {
          // Check JSON syntax
          try {
            JSON.parse(value);
          } catch {
            return t('form.json.parseError');
          }
          // Check Monaco markers
          if (monacoErrorRef.current) {
            return monacoErrorRef.current;
          }
          return true;
        },
      },
    };
  }, [controllerProps, t, monacoErrorRef]);

  const {
    field: { value, onChange: fOnChange, ...restField },
    fieldState,
  } = useController<T>(enhancedControllerProps);
```

In react-hook-form

```typescript
export type UseControllerProps<TFieldValues extends FieldValues = FieldValues, TName extends FieldPath<TFieldValues> = FieldPath<TFieldValues>, TTransformedValues = TFieldValues> = {
        name: TName;
        rules?: Omit<RegisterOptions<TFieldValues, TName>, 'valueAsNumber' | 'valueAsDate' | 'setValueAs' | 'disabled'>;
        shouldUnregister?: boolean;
        defaultValue?: FieldPathValue<TFieldValues, TName>;
        control?: Control<TFieldValues, any, TTransformedValues>;
        disabled?: boolean;
};
```


## Supported JSON Schema Features

### Basic Types
- `string` (with formats: email, uri, password)
- `number` / `integer`
- `boolean`
- `object` (nested)
- `array` (dynamic add/remove)

### Validation Keywords
- `required` - Required field validation
- `minimum` / `maximum` - Number constraints
- `minLength` / `maxLength` - String length constraints
- `pattern` - Regex validation
- `format` - Format validation (email, uri, etc.)
- `enum` - Enumerated values
- `const` - Constant values
- `default` - Default values

### Complex Patterns
- `oneOf` - Select one schema variant
- `dependencies` - Conditional field requirements
- `anyOf` - Not supported (shows warning message)
- `allOf` - Partial support (schema merging in utils)

### Custom Extensions
- `x-widget` - Override widget selection (extensibility hook)
- `x-props` - Pass custom props to widget (planned)
- `x-hidden` - Hide field (planned)

## Usage Examples

### Basic Form

```typescript
import { SchemaForm } from '@/components/schema-form';

const schema = {
  type: 'object',
  properties: {
    name: {
      type: 'string',
      title: 'Name',
      minLength: 1,
    },
    age: {
      type: 'integer',
      title: 'Age',
      minimum: 0,
      maximum: 120,
    },
    email: {
      type: 'string',
      format: 'email',
      title: 'Email Address',
    },
    active: {
      type: 'boolean',
      title: 'Active',
      default: true,
    },
  },
  required: ['name', 'email'],
};

function MyForm() {
  const [formData, setFormData] = useState({});

  return (
    <SchemaForm
      schema={schema}
      value={formData}
      onChange={setFormData}
      validationMode="onSubmit"
    />
  );
}
```

### Form with oneOf

```typescript
const authSchema = {
  type: 'object',
  oneOf: [
    {
      title: 'API Key Authentication',
      properties: {
        auth_type: { const: 'api_key' },
        api_key: { type: 'string', title: 'API Key' },
      },
      required: ['api_key'],
    },
    {
      title: 'Basic Authentication',
      properties: {
        auth_type: { const: 'basic' },
        username: { type: 'string', title: 'Username' },
        password: { type: 'string', format: 'password', title: 'Password' },
      },
      required: ['username', 'password'],
    },
  ],
};
```

### Form with Dependencies

```typescript
const configSchema = {
  type: 'object',
  properties: {
    enable_caching: {
      type: 'boolean',
      title: 'Enable Caching',
    },
    cache_ttl: {
      type: 'integer',
      title: 'Cache TTL (seconds)',
      minimum: 0,
    },
    cache_size: {
      type: 'integer',
      title: 'Cache Size (MB)',
      minimum: 1,
    },
  },
  dependencies: {
    enable_caching: ['cache_ttl', 'cache_size'],
  },
};
```

## Error Handling

### Validation Errors

AJV validation errors are automatically transformed into user-friendly messages:

| AJV Keyword | User-Friendly Message |
|-------------|----------------------|
| `required` | "This field is required" |
| `type` | "Expected type {type}" |
| `format` | "Invalid {format} format" |
| `minimum` | "Must be at least {limit}" |
| `maximum` | "Must be at most {limit}" |
| `minLength` | "Must be at least {limit} characters" |
| `maxLength` | "Must be at most {limit} characters" |
| `pattern` | "Does not match required pattern" |
| `enum` | "Must be one of: {values}" |


## Testing

### Unit Tests
- `ajvResolver.test.tsx` - Resolver validation logic
- `schemaParser.test.tsx` - Schema parsing utilities
- Renderer tests for each complex pattern

### E2E Tests (Planned)
- `e2e/tests/plugins.schema-form.spec.ts` - End-to-end plugin configuration

## Migration Guide

### For Plugin Developers

**Before** (JSON Editor Only):
```typescript
// Users had to manually write JSON
{
  "limit": 100,
  "time_window": 60,
  "key": "remote_addr"
}
```

**After** (Form View Available):
- Toggle to "Form View"
- Fill in fields with labels and descriptions
- Automatic validation with helpful error messages
- Still have JSON view available for advanced users

### For Dashboard Developers

**Adding a New Plugin Schema**:
1. Ensure your plugin's JSON Schema is available from APISIX Admin API
2. The schema will automatically render in form view
3. No additional UI code needed!

**Customizing Widget Rendering**:
```typescript
import { registerWidget } from '@/components/schema-form';

// Register custom widget for specific format
registerWidget({
  type: 'string',
  format: 'cron',
  widget: CronPickerWidget,
  priority: 100,
});
```

## API Reference

### SchemaForm Props

```typescript
interface SchemaFormProps {
  schema: JSONSchema7;                    // Required
  value?: Record<string, unknown>;        // Current form values
  onChange?: (value: Record<string, unknown>) => void;
  onValidate?: (errors: ValidationError[]) => void;
  readonly?: boolean;                     // Default: false
  name?: string;                          // For nested forms
  validationMode?: 'onChange' | 'onBlur' | 'onSubmit'; // Default: 'onSubmit'
}
```

### Widget Registry

```typescript
interface WidgetMapping {
  type?: string | string[];              // JSON Schema type
  format?: string;                       // JSON Schema format
  widget: ComponentType<any>;            // React component
  props?: Record<string, unknown>;       // Default props
  condition?: (schema: JSONSchema7) => boolean; // Custom condition
  priority?: number;                     // Higher = more priority
}

// Register custom widget
registerWidget(mapping: WidgetMapping): void

// Get widget for schema
getWidget(schema: JSONSchema7): ComponentType | null
```


## Developer Documentation

### Adding a New Renderer

1. Create renderer file in `src/components/schema-form/renderers/`
2. Implement `FieldRendererProps` interface
3. Use existing FormItem components
4. Handle validation rules
5. Export from `renderers/index.ts`
6. Update `SchemaFormField.tsx` to use new renderer

### Extending Widget Registry

```typescript
// 1. Create custom widget component
const ColorPickerWidget = ({ name, control, label, ...props }) => {
  const { field } = useController({ name, control });
  return <ColorInput {...field} label={label} {...props} />;
};

// 2. Register widget
import { registerWidget } from '@/components/schema-form';

registerWidget({
  type: 'string',
  format: 'color',
  widget: ColorPickerWidget,
  priority: 100,
});

// 3. Use in schema
const schema = {
  properties: {
    theme_color: {
      type: 'string',
      format: 'color',
      title: 'Theme Color',
    },
  },
};
```

## About ME

I am currently a university student from NUS (Final year) studying Computer Science

I have done several projects and have used JSON schema in one of my internships before. That time I was using JSON forms to render the forms automatically but it works the same way if we build from scratch I believe.

### Steps 

### Must-Have Features
- [ ] **Reusable SchemaForm Component** - Renders basic types: string, number, integer, boolean, object, array
- [ ] **Enum Support** - Select dropdowns for enumerated values with defaults and constraints
- [ ] Required fields, regex supports, etc..
- [ ] **Complex Schema Patterns**:
  - [ ] `oneOf` - Select dropdown to choose between schema variants with dynamic field rendering
  - [ ] `dependencies` - Conditional field visibility based on trigger field values
- [ ] **Validation Pipeline** - AJV-based validation with react-hook-form integration, displaying errors in UI
- [ ] **Plugin Editor Integration** - Toggle between JSON and Form views with localStorage persistence
- [ ] **Extensible Architecture** - Widget registry for custom schema-to-component mappings
- [ ] `anyOf` support (marked as not supported with clear UI message)

### Result for the Apache Community

- Additional support for JSON schema for the users of Apisix so that it is easier for them to know the structure of the schemas rather than second-guessing them

#### Scheduling

I might have to juggle an ongoing internship but I can spend my nights and weekends doing this

