Adicionada camada de serviço, controller REST e tratamento global de exceções para Equipamento:

Criado EquipamentoController com endpoints GET /equipamentos/{id} e POST /equipamentos
Criado EquipamentoService isolando as regras de negócio (busca, cadastro e listagem)
Implementa validação de patrimônio duplicado no cadastro
Garante que novos equipamentos sejam cadastrados como disponíveis
Adiciona exceção customizada NaoEncontradoException
Cria record ErroResposta para padronizar mensagens de erro
Adiciona TratadorDeErros com @RestControllerAdvice para capturar NaoEncontradoException e retornar HTTP 404
Refatora EquipamentoService para usar NaoEncontradoException ao invés de ResponseStatusException diretamente


Neste commit, evoluímos o módulo de equipamentos separando responsabilidades e padronizando o tratamento de erros.

1. Camada de Controller — EquipamentoController
Responsável por receber as requisições HTTP e devolver as respostas. Ele delega o processamento para o service.

GET /equipamentos/{id} → busca um equipamento pelo ID
POST /equipamentos → cadastra um novo equipamento, validando os dados com @Valid
2. Camada de Service — EquipamentoService
Concentra as regras de negócio:

buscar(id): procura o equipamento no banco. Se não encontrar, lança NaoEncontradoException.
cadastrar(equipamento): verifica se o patrimônio já existe para evitar duplicatas e define o equipamento como disponível automaticamente.
listar(tipo): retorna todos os equipamentos ou filtra por tipo.
3. Tratamento de exceções
Criamos três componentes para tratar erros de forma centralizada:

NaoEncontradoException: exceção customizada que representa o erro de recurso não encontrado.
ErroResposta: um record simples que define o formato da resposta de erro, por exemplo { "message": "..." }.
TratadorDeErros: classe anotada com @RestControllerAdvice que captura exceções globalmente e devolve a resposta HTTP apropriada.
Por que usar @RestControllerAdvice?
Sem ele, cada controller precisaria lidar com seus próprios erros. Com ele, escrevemos o tratamento uma única vez e ele vale para toda a aplicação.

O @ExceptionHandler(NaoEncontradoException.class) indica qual método deve ser executado quando aquela exceção específica for lançada.

Fluxo completo de um erro
Cliente faz GET /equipamentos/99
Controller chama service.buscar(99)
Service não encontra o equipamento e lança NaoEncontradoException
TratadorDeErros captura a exceção
Retorna HTTP 404 com o corpo:
{
  "message": "Equipamento não encontrado"
}
Benefícios dessa estrutura
Separação de responsabilidades: controller cuida da web, service cuida da regra de negócio.
Código reutilizável: o tratador de erros serve para toda a aplicação.
Respostas padronizadas: todos os erros seguem o mesmo formato.
Facilidade de manutenção: mudar uma mensagem ou status fica centralizado.