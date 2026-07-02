# Repositorio Scripts #

Este repositório contém os scripts para correr e manter o cluster do GKE

## GitActions ##

Ao empurrar alguma mudança para o reposítorio, os scripts são reaplicados, e qualquer mudança feita é aplicada no cluster. Caso os componentes sejam desligados manualmente (*kubectl delete deployments*, por exemplo), é necessário recorrer à ação "Rerun Jobs" para voltar a aplicar os scripts

## Serviços ##

Todos os serviços incluém o configmap, o service (que expõe os serviços internamente uns para os outros),o  que deployment configura o deployment dito, os recursos e os probes. Além disso incluí também um secret (que configura as credenciais na ausência do screts manager) e o hpa, que configura o scaling da aplicação.

## Base de dados ##

Os scripts da base de dados não incluem secret nem hpa. Incluém o pvc, que configura o volume permanente na cloud, o service que expõe a bd internamente, e o importer para correr o programa python que insere os dados dos datasets na base de dados.

## Outros scripts ##

Outros serviços incluidos são os serviços de monitoring em AuthForum, que incluem o Prometheus e o Grafana. Location também incluí deployments e services para o serviço de cache Aside.
Por último, Ingress os routes publicos e espera que o Google Cloud atribua um IP externo ao programa.