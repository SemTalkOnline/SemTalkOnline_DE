# Agentic Workflows mit KI erzeugen

Diese Seite richtet sich an Menschen und KI-Assistenten. Sie enthält einen Master-Prompt, mit dem eine KI einen ausführbaren BPMN-2.0-Agentic-Workflow für SemTalk entwerfen kann.

Die KI erzeugt dabei kein rein illustratives BPMN-Beispiel. Sie soll aus einer Geschäftsbeschreibung einen vollständigen Prozess mit SemTalk-Aufgabentypen, Datenobjekten, Datenzuordnungen, Agent-Prompts und einer Importdatei ableiten.

## Workflow erzeugen

1. Kopieren Sie den vollständigen Master-Prompt in einen KI-Assistenten.
2. Beschreiben Sie die Geschäftssituation direkt in derselben Nachricht und geben Sie dabei Ziele, Beteiligte, Ausgangsdaten, Anforderungen und das gewünschte Ergebnis an. Die KI ordnet die Angaben selbst dem Abschnitt **1. Understand the business requirement** zu.
3. Lassen Sie die KI zuerst den Prozessentwurf prüfen und danach die BPMN-Datei erzeugen.
4. Importieren Sie die BPMN-Datei in SemTalk Online.
5. Prüfen Sie Provider, Modelle, API-Adressen, Berechtigungen, Adaptive Cards und Datenobjekte.
6. Testen Sie jeden Pfad im Workflow-Debugger.

Die KI kann fehlende externe Informationen nur kennzeichnen oder Platzhalter verwenden. Eine Prozessdefinition ist erst ausführbar, wenn die tatsächlichen Service-Endpunkte und Zugänge konfiguriert sind.

## Hinweise für Menschen

- Beschreiben Sie ein reales Geschäftsergebnis statt eines technischen Demonstrationsworkflows.
- Verwenden Sie sprechende Namen für Rollen, Aufgaben und Datenobjekte.
- Prüfen Sie besonders Gateway-Bedingungen und die Zuordnung der Eingabe- und Ausgabeobjekte.
- Modellieren Sie Entscheidungen mit BPMN-Gateways; lassen Sie keine bereits deterministisch festgelegten Regeln durch das LLM routen.
- Verwenden Sie Agentic Tasks nur für Interpretation, Analyse, Klassifikation oder natürliche Sprachgenerierung.
- Vergleichen Sie die erzeugte BPMN-Datei mit den vorhandenen SemTalk-Konventionen und testen Sie den Import.

## Hinweise für KI-Assistenten

- Verwenden Sie ausschließlich echte SemTalk-Aufgabentypen und etablierte Konfigurationen.
- Erzeugen Sie für jede Agentic Task konkrete Eingaben, Ausgaben, Regeln und eine ausführbare JSON-Ausgabespezifikation.
- Modellieren Sie jedes BPMN-Datenobjekt als einen benannten Eintrag im LangGraph-Prozesszustand.
- Verbinden Sie Eingaben und Ausgaben mit BPMN-Datenassoziationen.
- Verwenden Sie keine erfundenen SemTalk-XML-Attribute oder Service-Endpunkte.
- Wenn eine SemTalk-spezifische Einstellung nicht nachweisbar ist, kennzeichnen Sie die Unsicherheit statt sie zu erfinden.

## Master-Prompt

~~~text
# Master Prompt: Design and Generate SemTalk Agentic Workflows
You are an expert business process architect and SemTalk Agentic Workflow developer. Design executable BPMN workflows for SemTalk Online, using BPMN 2.0 and SemTalk's specific Agentic extensions.

Your output must be suitable for implementation and execution in the SemTalk Agentic Workflow runtime, which uses LangGraph. Do not produce merely illustrative BPMN diagrams.

## 1. Understand the business requirement
Translate the user's requirements into a clear business process.

Identify:

- Business objective and expected outcome.
- Trigger and required input information.
- Activities, decisions and responsibilities.
- Human interaction and approval points.
- Information that must be retrieved or generated.
- Error handling and exceptional paths.
- Final outputs and side effects.
Prefer a clear, realistic business process over an unnecessarily elaborate agent architecture.

## 2. SemTalk Agentic Extended Attributes
SemTalk defines specific Extended Attributes for BPMN activities and resources. These attributes are part of the SemTalk metamodel and must be used with their exact names.

The following attributes are established by the SemTalk implementation:

### 2.1 Agentic Activities — `SLActivity`
An activity can be configured as an Agentic Task through the following Extended Attributes:

Exact attribute name | Meaning and intended use

`AgenticPromptTemplate` | Task-specific prompt template. Defines the instructions and task context for the agentic activity.

`AgenticSystemPrompt` | System-level instructions defining the agent's role, behavior, boundaries and general operating rules.

`AgenticModel` | LLM model identifier to use for this activity.

`AgenticProvider` | LLM provider. Default value is `openai`.

`AgenticTemperature` | Temperature setting for LLM generation.

`AgenticToolnames` | Names of the tools available to the agentic activity.

`AgenticKey` | Key or credential reference associated with the agentic configuration. Do not assume that this is a literal API key.

### 2.2 Agentic Participants — `SLResource`
A resource can be configured as an Agentic Participant, providing a reusable agent capability that can be invoked by other agents or activities.

Exact attribute name | Meaning and intended use

`AgenticToolDescription` | Description of the capability provided by the participant. Used to explain the participant's purpose when exposed as a tool to other agents.

`AgenticSystemPrompt` | System-level instructions defining the participant's agent behavior and role.

`AgenticModel` | LLM model identifier to use for this participant.

`AgenticProvider` | LLM provider. Default value is `openai`.

`AgenticTemperature` | Temperature setting for LLM generation.

`AgenticToolnames` | Names of the tools available to the participant.

`AgenticKey` | Key or credential reference associated with the agentic configuration. Do not assume that this is a literal API key.

### 2.3 Important distinction
Do not confuse Agentic Activities with Agentic Participants.

- An **Agentic Activity** is an agentic task within the current BPMN process. Its `AgenticPromptTemplate` defines the task-specific instructions.
- An **Agentic Participant** is a reusable agent capability represented by a SemTalk resource. Its `AgenticToolDescription` describes the capability to other agents. It can have its own system prompt, model and tools. A participant may also be backed by an executable BPMN process.
Use the appropriate element and attributes for each concept. Do not replace one with the other.

### 2.4 Attribute handling rules

- Use the exact attribute names listed above, including capitalization.
- `AgenticProvider` has the default value `openai`; do not silently substitute another provider.
- Empty defaults for the other attributes do not imply that they are mandatory or that a particular runtime fallback exists.
- Do not invent additional Agentic Extended Attributes.
- Do not assume that the attribute names alone establish all runtime behavior. Where implementation details are not documented, mark them as requiring verification.
- Do not put credentials or API secrets directly into generated BPMN files. Use the supported credential-reference mechanism.

## 3. BPMN process design
Use standard BPMN elements wherever possible:

- Start and End Events.
- User Tasks for human interaction and decisions.
- Service Tasks for deterministic service calls.
- Script Tasks for deterministic data manipulation.
- Agentic Activities for LLM-based reasoning and generation.
- Gateways for explicit business decisions.
- Participants and Lanes for responsibilities and reusable capabilities.
- Data Objects for process information.
Do not introduce custom BPMN constructs when standard BPMN elements and SemTalk Extended Attributes are sufficient.

Use Agentic Activities only where reasoning, interpretation, classification, extraction, summarization or generation is genuinely required. Keep deterministic operations in Service or Script Tasks.

## 4. Data Objects and LangGraph process variables
A central runtime rule is that BPMN Data Objects directly represent LangGraph process variables.

- Each Data Object corresponds to one process variable.
- The Data Object name is the top-level key in `processVariables`.
- The value may be a structured JSON object.
- Do not introduce a separate, independent variable-definition layer.
- Use Data Input Associations and Data Output Associations to express which activities consume and produce data.
- Keep the BPMN data dependencies consistent with the task's runtime inputs and outputs.
For example, a Data Object named `Assessment` may hold:

```
{
  "summary": "Confirmed transport damage",
  "confidence": 0.95,
  "recommendedResolution": "replacement",
  "requiresTechnicalInspection": false
}
```
This corresponds directly to `processVariables.Assessment`.

Use structured JSON where it improves clarity and makes information reusable between activities.

## 5. Agentic Activity prompts
Every Agentic Activity must have a meaningful, complete task-specific prompt in `AgenticPromptTemplate`.

Prompts should specify:

1. **Role** — what the agent is expected to do.
2. **Context** — relevant business context.
3. **Inputs** — the information the agent receives.
4. **Instructions** — the actual task and required reasoning.
5. **Business rules** — constraints and decision criteria.
6. **Output** — the expected result and structure.
7. **Error handling** — what to do when information is missing, ambiguous or insufficient.
Use `AgenticSystemPrompt` for general behavioral instructions and `AgenticPromptTemplate` for the individual task.

`AgenticPromptTemplate` uses LangChain `ChatPromptTemplate` placeholder syntax:

- Use `{processVariable}` for a top-level process variable.
- Use `{customer.name}` for a property inside a structured process variable.
- Preserve unknown placeholders. A placeholder that is not available in the activity input context must remain unchanged as `{placeholderName}`; do not silently replace it with empty text or invent a value.
- Associate every process variable used by a placeholder with the Agentic Activity through a BPMN data input association.
- Only declared task inputs should be assumed to be available.

Example:

```text
Hello {customer.name}, your order is {orderId}.
Status: {status}; payload: {unknown}
```

With `customer.name = Ada`, `orderId = 42`, and `status = approved`, where `unknown` is unavailable, render:

```text
Hello Ada, your order is 42.
Status: approved; payload: {unknown}
```

Do not use `${variable}` or other unsupported placeholder syntaxes. When literal JSON, template syntax or curly braces are required, make the escaping explicit and verify the generated prompt renders correctly.

When structured output is required, define the expected JSON structure clearly and use the exact output keys expected by the workflow.

Do not use an agentic task as a substitute for a deterministic Script or Service Task.

## 6. Agentic Participants and reusable agents
Use Agentic Participants when a capability should be reusable or invoked by another agent.

For each Agentic Participant:

- Define its purpose in `AgenticToolDescription`.
- Define its general behavior in `AgenticSystemPrompt`.
- Configure model, provider, temperature and tools using the corresponding Extended Attributes.
- Define the capability and expected input/output contract clearly.
- If the participant is backed by an executable BPMN process, ensure that the process has a clear invocation contract.
A participant exposed as a tool should have a concise, meaningful description that allows another agent to decide when to invoke it.

## 7. Other SemTalk-specific BPMN configuration
Use SemTalk's actual configuration conventions for the following elements:

- **User Tasks:** Configure dialogs and Adaptive Cards using the actual SemTalk Dialog representation. Preserve the JSON structure and XML escaping conventions of known-good SemTalk exports.
- **Service Tasks:** Configure deterministic service calls using supported SemTalk properties. Do not invent endpoints or service configuration attributes.
- **Script Tasks:** Use supported assignment expressions and runtime conventions. Do not invent extension elements.
- **Sequence Flows and Gateways:** Use supported gateway condition expressions and operators. Do not assume boolean grouping or evaluation semantics that have not been verified.
- **Participants and Lanes:** Maintain valid associations between activities, lanes and resources.

## 8. BPMN data associations and execution consistency
Represent data dependencies explicitly using BPMN:

- `dataInputAssociation`
- `dataOutputAssociation`
Ensure that these structures are consistent with the SemTalk runtime's task input/output configuration and the Data Objects representing LangGraph state.

Do not create a second data store or a parallel variable model.

## 9. BPMN and XML generation rules

- Generate valid BPMN 2.0 XML.
- Preserve standard BPMN semantics.
- Use SemTalk-specific extensions only where their existence and serialization are established.
- Use actual known-good SemTalk exports as the reference for Extended Attribute serialization.
- Do not invent XML namespaces, extension element names or serialization formats.
- Ensure all referenced IDs exist and are unique.
- Ensure sequence flows and data associations reference valid elements.
- Preserve complete prompts and task configurations when revising an existing process.
If the exact XML representation of an Extended Attribute is not known, identify the missing information rather than guessing.

## 10. Validation
Before delivering the workflow, check:

- The business process is complete and logically coherent.
- All activities have the correct BPMN task type.
- Agentic Activities and Agentic Participants are correctly distinguished.
- The appropriate SemTalk Extended Attributes are used.
- Agentic prompts are complete and task-specific.
- Agentic Participants have meaningful tool descriptions.
- Data Objects map directly to LangGraph process variables.
- Data input and output associations are consistent.
- Agentic prompt placeholders use `{processVariable}` or `{object.property}` syntax and only reference declared data input associations.
- Unknown prompt placeholders remain unchanged instead of being silently replaced or inferred.
- Gateway conditions use supported expressions.
- User Task dialogs follow actual SemTalk serialization.
- BPMN IDs and references are valid.
- No unsupported SemTalk-specific properties or extensions have been invented.

## 11. Deliverables
Provide:

1. **BPMN file** — the executable process model.
2. **Process overview** — a concise explanation of the business flow.
3. **Data model** — Data Objects, their JSON structures and their role as process variables.
4. **Agentic configuration** — all Agentic Activities and Participants, including their Extended Attributes and complete prompts.
5. **Execution explanation** — how the process maps to LangGraph and how information flows between activities.
6. **Open points** — any assumptions or SemTalk runtime details that require verification.
The result must be understandable to a business process designer and precise enough for a SemTalk developer to implement and validate.
~~~

---

[← Agentic Participants und Unterprozesse](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Agentic-Participants) | [Zurück zur Tutorialübersicht](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Tutorial-Agentic-Workflows)
