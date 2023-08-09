# Jekyll en Ubuntu
Instalar dependencias 
[Enlace permanente](https://jekyllrb.com/docs/installation/ubuntu/#install-dependencies)
Instale Ruby y otros 
[requisitos previos](https://jekyllrb.com/docs/installation/#requirements) :

```Shell 
sudo apt-get install ruby-full build-essential zlib1g-dev
``` 

Evite instalar paquetes de RubyGems (llamados gemas) como usuario raíz. En su lugar, configure un directorio de instalación de gemas para su cuenta de usuario. Los siguientes comandos agregarán variables de entorno a 
su `~/.bashrcarchivo` para configurar la ruta de instalación de la gema:

```Shell
echo '# Install Ruby Gems to ~/gems' >> ~/.bashrc
echo 'export GEM_HOME="$HOME/gems"' >> ~/.bashrc
echo 'export PATH="$HOME/gems/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Finalmente, instala Jekyll y Bundler:

```Shell
gem install jekyll bundler
```

¡Eso es todo! Estás listo para comenzar a usar Jekyll.