O circuito utiliza um transistor NPN (ex: BC337) como um interruptor eletrônico.

O GPIO do ESP32 fornece uma pequena corrente para a base do transistor, ativando-o.

Isso permite que a corrente flua do coletor ao emissor, fechando o circuito do botão de Power da placa-mãe.

O efeito é equivalente a pressionar o botão de ligar do PC por cerca de 1 segundo.

Essa lógica é semelhante ao funcionamento de um relé, mas com menos peças e acionamento rápido e silencioso.