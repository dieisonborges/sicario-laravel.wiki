# Tabela: Tickets

Tem por finalidade armazenar os tickets (bilhetes) de manutenção. Quando algum equipamento apresentar falha, será computado nesta tabela o registro da ocorrência e criado um acompanhamento da falha.

Tabela: **tickets**

Campos:

* id (pk)
* equipamento_id (fk)
* user_id (fk)
* ocorrencia
* data_hora_ocorrencia
