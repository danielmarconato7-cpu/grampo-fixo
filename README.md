# FDDS | Grampo Fixo

Aplicação Python + Streamlit para gestão do projeto Grampo Fixo.

## Publicação gratuita no Streamlit Community Cloud

1. Crie uma conta em https://github.com/ (ou entre na sua).
2. Crie um repositório novo, por exemplo `grampo-fixo-mrp`.
3. Envie para esse repositório os arquivos `app.py`, `requirements.txt`, `.gitignore` e `README.md`.
4. Acesse https://share.streamlit.io/ e entre com a mesma conta GitHub.
5. Clique em **Create app** e escolha o repositório `grampo-fixo-mrp`.
6. Selecione a branch `main` e o arquivo principal `app.py`.
7. Em **App URL**, você pode escolher um endereço curto, por exemplo `grampo-fixo-mrp`.
8. Clique em **Deploy**. Ao terminar, o Streamlit fornecerá um endereço público `*.streamlit.app` para compartilhar.

## Dependências

As dependências Python estão listadas em `requirements.txt`.

## Observação sobre os dados

O aplicativo usa SQLite em `database/mrp.db`. O banco é criado automaticamente
na primeira inicialização. O armazenamento local do Streamlit Community Cloud
não é garantido como persistente; portanto, alterações feitas no banco podem
ser perdidas quando o ambiente for reiniciado ou recriado. Para guardar dados
permanentemente, será necessário migrar o banco para um serviço externo ou
configurar armazenamento persistente.
