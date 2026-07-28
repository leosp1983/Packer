## Playbook para automatizar a criação de templates Linux no vSphere

Esse projeto tem como objetivo automatizar a criação de imagens base via Packer + Ansible, para os datacenters Alphaville, SP e RJ, e para as versões RHEL 6, 7 e 8.

### Rodando o Playbook:

Para rodar basta ter o ansible instalado e rodar o comando:
```
ansible-playbook -i hosts packer.yml -e "datacenter=SP SO='RHEL 8' username=... password=... iso_paths=..."
```

Esse playbook tem um job criado no ansible Tower (AAP).

### Issues ###
Para o Datacenter Alphaville:
Como a vcenter esta na versão 6.5, mas o ESXi esta na versão 6.0, conforme o issue registrado [aqui](https://github.com/jetbrains-infra/packer-builder-vsphere/issues/120). Não será possivel fazer toda a automatização da criação do template. O boot_comand foi retirado da configuração do build e esse passo deverá ser feito manualmente.

Depois de rodar o playbook, o Packer irá criar a VM e o usuário terá 60s para acessar a console do vCenter, acessar o terminal da VM e informar o parâmetro do kickstart:

```
tab
ks=hd:fd0:/ks.cfg
```

### Nao usar a iso minimal do CentOS ###

## Segurança

- **Achado crítico**: os kickstarts (`files/ks6.cfg`, `ks7.cfg`, `ks7_new.cfg`, `ks8.cfg`, `ks8_2.cfg`) continham o **hash real (crypted) da senha de root**, reutilizado em todos os arquivos — substituído por `{{ ROOT_PASSWORD_HASH }}`.
- **Achado crítico**: `files/ks-sp.cfg` continha a **senha real de root em texto plano** (`rootpw`) — substituída por `{{ ROOT_PASSWORD }}`.
- **Achado crítico**: os builds Packer (`files/build-rhel6-sp.json`, `build-rhel7-sp.json`, `build-rhel8-sp.json`, `build-rhel8-sp2.json`) continham a **senha SSH real** usada para provisionar as VMs recém-criadas — substituída por `{{ ssh_build_password }}`.
- **Recomenda-se fortemente rotacionar todas essas credenciais**, já que estiveram expostas em texto plano/hash reversível neste repositório.
- O IP público real de um proxy HTTP corporativo, os IPs internos reais (rede/DNS/gateway) e os hostnames internos reais (vCenter, ESXi, Ansible Tower) genericizados, consistente com o mapeamento já usado em outros projetos desta migração.
- O diretório `.vagrant/` (que continha uma chave privada SSH gerada localmente pelo Vagrant, além de metadados da VM local) foi removido do repositório e adicionado ao `.gitignore` — é conteúdo gerado localmente, não deve ser versionado.
- As credenciais do vCenter (`username`/`password`) já eram passadas via variáveis externas (`{{username}}`/`{{password}}`) — mantidas como estão.
