# Prerequisite
- neovim v0.8 ([here](https://neovim.io/))
- nvm - Node Version Manager ([here](https://github.com/nvm-sh/nvm))
- python3 ([here](https://www.python.org/downloads/))
- jabba - (cross-platform) Java Version Manager ([here](https://github.com/shyiko/jabba))
- git - version control system ([here](https://git-scm.com/))
- wget - package for retrieving files using HTTP, HTTPS, FTP and FTPS ([here](https://www.gnu.org/software/wget/))
- curl - command line tool and library for transferring data with URLs (since 1998) ([here](https://curl.se/))
- unzip ([here](https://www.tecmint.com/install-zip-and-unzip-in-linux/))
- tar ([here](https://www.gnu.org/software/tar/))
- zsh ([here](https://github.com/ohmyzsh/ohmyzsh/wiki/Installing-ZSH))
- luarocks ([here](https://luarocks.org/))
- g++ ([here](https://gcc.gnu.org/install/))
- make ([here](https://www.gnu.org/software/make/))
# Installing
1. Install latest LTS version of Node.JS
    ```cmd
    nvm install --lts
    ```
2. Install Java 17
    ```cmd
    jabba install openjdk@1.17.0
    ```
3. Clone the neovim config
    ```cmd
    git clone https://github.com/baobaoit/beande.git ~/.config/nvim
    ```
    **NOTE**:
      - `~`: this is the user home directory (Linux/Mac)
4. Install `tree-sitter-cli` for `nvim-treesitter`
    ```cmd
    npx yarn global add tree-sitter-cli
    ```
5. Install `pip3`
    ```cmd
    curl https://bootstrap.pypa.io/get-pip.py | python3 -
    ```

    5.1. Install `python3.10-venv` (Linux)

        
        sudo apt install -y python3.10-venv
        

6. Change the working directory to `~/.config/nvim`
   ```cmd
   cd ~/.config/nvim
   ```
7. Get the submodules
   ```cmd
   git submodule init && git submodule update
   ```
8. Build `fernflower` - Unofficial mirror of FernFlower Java decompiler (All pulls should be submitted upstream): [here](https://github.com/fesh0r/fernflower)
   ```cmd
   cd pack/fernflower && ./gradlew clean build -x test && cd ../..
   ```
9. Open `init.lua` 2 times with `nvim init.lua`
   - The first time is for packer bootstrapping, then use command `:q` to quit.
   - The second time is for setup some third-party.