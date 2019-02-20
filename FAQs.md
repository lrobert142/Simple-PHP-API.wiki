# I don't have composer installed, how can I run this project?

Download and install Composer. If you don't want to install composer on your system locally, you can install it in the API server container by running the following:

1. SSH into the API server container `docker exec -it api_server /bin/bash`
1. [Install Composer as per its *nix install guide](https://getcomposer.org/download/)
1. Install all dependencies via `php composer.php install`

As the local dir is mounted to the container, you should only need to run this command once. From then on the dependencies should be installed and the composer PHAR available