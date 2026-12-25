# vms-proto-go

Contratos Protocol Buffers e clientes gRPC em Go para os serviços de vídeo do VMS. O módulo inclui os contratos compartilhados de catálogo, autenticação, mídia, leases e controle do Engine.

## Instalação

O módulo requer Go 1.25 ou superior.

```sh
go get github.com/macielcr7/vms-proto-go@v0.4.0
```

Os pacotes de mensagens e clientes ficam em [gen/](gen/). Os esquemas em [proto/](proto/) são a fonte para regenerar esses pacotes.

## Novidades da v0.4.0

O serviço de sistema recebe lotes de medições WebRTC por sessão e consulta o histórico agregado por câmera. Quem implementa a interface Go diretamente deve atualizar os métodos e os clientes simulados.

No catálogo, usar `clear_condominium` em `UpdateDvrRequest` solicita a remoção explícita do vínculo. Para transferir o DVR, enviar apenas `condominium_id`. Omitir ambos mantém o condomínio atual.

## Geração dos contratos

Instale o [Buf CLI 1.50.0](https://github.com/bufbuild/buf/releases/tag/v1.50.0) e mantenha os plugins Go no `PATH`.

```sh
go install google.golang.org/protobuf/cmd/protoc-gen-go@v1.36.11
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@v1.5.1

buf lint
buf generate
go test ./...
```

Para revisar uma alteração de contrato, gere um descritor da versão anterior com `buf build` e use esse arquivo em `buf breaking --against`.
