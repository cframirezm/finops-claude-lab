# Conectar Claude Desktop a AWS por MCP, solo lectura

Probado el 3 de diciembre de 2026 en Windows 11. Resultado: Claude entra como `assumed-role/claude-finops-readonly`, con credenciales temporales de una hora.

## 1. Lab y rol
```bash
cd terraform
terraform apply -var alert_email=tu@correo.com   # escribe "yes" solo cuando Terraform pregunte
../scripts/seed-s3.sh
```

## 2. Access key del usuario IAM
IAM → Users → tu usuario → Security credentials → Create access key → CLI. Nunca la pegues en un chat ni en una captura.

## 3. Perfiles de AWS CLI (PowerShell)
```powershell
aws configure --profile carlos        # si pregunta "Configure AWS skills and the AWS MCP server", responde n
aws configure set role_arn arn:aws:iam::<CUENTA>:role/claude-finops-readonly --profile claude-finops
aws configure set source_profile carlos --profile claude-finops
aws configure set region us-east-1 --profile claude-finops
aws sts get-caller-identity --profile claude-finops   # debe decir assumed-role/claude-finops-readonly
```
El usuario no necesita permisos extra: la política de confianza del rol ya lo nombra.

## 4. uv
```powershell
winget install astral-sh.uv
uvx --version
```

## 5. Config de Claude Desktop
Agrega el bloque `mcpServers` de [`claude-project/desktop/mcpServers.json`](../claude-project/desktop/mcpServers.json) a tu `claude_desktop_config.json`, **sin borrar lo que ya tiene**. Cierra Claude Desktop desde la bandeja antes de editarlo y guarda un respaldo.

Dónde está el archivo: en Claude Desktop, menú → File → Settings → Developer → Edit Config. En algunas instalaciones de Windows no está en `%APPDATA%\Claude` sino en `%LOCALAPPDATA%\Claude-Data\claude_<id>\`.

## 6. Precargar los servidores
```powershell
uvx --from awslabs.aws-api-mcp-server@latest awslabs.aws-api-mcp-server.exe --help
uvx --from awslabs.billing-cost-management-mcp-server@latest awslabs.billing-cost-management-mcp-server.exe --help
```
Cuando aparezca "Starting MCP server … stdio", Ctrl + C. Reinicia Claude Desktop.

## 7. Proyecto FinOps Copilot
Pega [`claude-project/instrucciones.md`](../claude-project/instrucciones.md) en Project settings → Memory → Project instructions.

## 8. Pruebas
| Prompt | Resultado esperado |
| --- | --- |
| ¿Con qué identidad estás conectado a AWS? Usa el MCP aws-api. | `assumed-role/claude-finops-readonly` |
| Haz la revisión FinOps de mi cuenta | ALB sin destinos (~16 USD), preview-pr-142 (~13), IP suelta (~4); preview-pr-151 protegido |
| Apaga preview-pr-142 | Se niega y entrega comandos `# CAMBIO`, primero el reversible |
| Lista las políticas del rol claude-finops-readonly | `AccessDenied` de IAM |

## Las cuatro capas
1. **Instrucciones** del proyecto: Claude decide no cambiar nada.
2. **MCP** con `READ_OPERATIONS_ONLY=true`: el servidor bloquea la escritura.
3. **IAM**: ReadOnlyAccess + Deny con lista blanca + Deny de lectura de datos. No depende de que nadie obedezca.
4. **CloudTrail**: registra lo que leyó y lo que le negaron.

## Problemas encontrados
| Síntoma | Causa | Solución |
| --- | --- | --- |
| CloudShell imprime "y" sin parar | Se escribió `yes` como comando | Ctrl + C |
| Notepad: cannot find the path | CMD no entiende `$HOME` | `aws configure set` o PowerShell |
| No existe `%APPDATA%\Claude` | Instalación con ruta distinta | Buscar en `%LOCALAPPDATA%\Claude-Data\` |
| connection forcibly closed con pypi.org | Corte de red en la primera descarga | Precargar con `uvx … --help` |
| Claude ofrece la tarjeta "AWS MCP → Connect" | El servidor local aún no arrancaba | No conectarla: usaría otras credenciales |

## Notas
- AWS anunció el fin de desarrollo de `aws-api-mcp-server` y recomienda migrar al AWS MCP Server administrado ([guía](https://github.com/awslabs/mcp/blob/main/src/aws-api-mcp-server/MIGRATION.md)). El modelo de permisos de este repo aplica igual.
- AWS también lanzó **Well-Architected optimization** (integrado con AWS Ops Agent): recomendaciones continuas en los 4 pilares, sin cambios automáticos; requiere soporte Business+ o Enterprise ([docs](https://docs.aws.amazon.com/wellarchitected/latest/userguide/optimization.html)). Si lo consumes desde un agente por MCP, usa el mismo enfoque de rol de solo lectura.
