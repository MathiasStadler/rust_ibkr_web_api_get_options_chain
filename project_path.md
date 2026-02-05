# project path
<!-- keep the format -->
## init new project folder
<!-- KtF-->
```bash <!-- markdownlint-disable-line code-block-style -->
project_name="rust_ibkr_web_api_get_options_chain"
echo ${project_name} 
# cd && mkdir <project_name> folder> && cd $_
# command 'cd' change to home folder from logged in user
# command 'mkdir' create the DIRECTORY(ies), if they do not already exist
# command `cd` <folder>`change to the folder
# command '$_' last argument of last command
cd && mkdir ${project_name} && cd $_

```
<!-- KtF -->
## Create a new rust based project inside the previously generated folder and update the rust binary's system wide to the last stable version
<!-- KtF -->
```bash <!-- markdownlint-disable-line code-block-style -->
touch project_path.md \
&& touch README.md \
&& touch FROM_HERE.md \
&& ln -s README.md README \
&& mkdir -p img \
&& curl --create-dirs --output-dir img -O  "https://raw.githubusercontent.com/MathiasStadler/link_symbol_svg/refs/heads/main/link_symbol.svg" \
&& echo "[1]: ./img/link_symbol.svg " >>project_path.md \
&& echo "[1]: ./img/link_symbol.svg " >>FROM_HERE.md \
&& echo "[1]: ./img/link_symbol.svg " >>README.md \
&& cargo init "." \
&& cargo add rustfmt \
&& rustup component add rustfmt \
&& mkdir examples \
&& cp src/main.rs examples/example.rs \
&& sed -i -e 's/world/example/g' examples/example.rs \
&& rustup show \
&& rustup check \
&& rustup toolchain uninstall stable \
&& rustup toolchain install stable \
&& export RUSTC_WRAPPER=sccache \
&& cargo list --update \
&& rustup update  --force \
&& rustup show \
&& rustup override set stable  \
&& cargo list --update \
&& cargo clippy \
&& cargo fmt --verbose \
&& cargo fix --workspace \
&& mkdir tests \
&& cargo build \
&& cargo run \
&& cargo run --example example
```
<!-- KtF -->
>[!NOTE]
>Symbol to mark web external links [![alt text][1]](./README.md)
<!-- spell-checker: disable  -->
<!-- spell-checker: disable  -->
<!-- keep the format -->
<!-- make folder and download the link sign vai curl -->
<!-- mkdir -p img && curl --create-dirs --output-dir img -O  "https://raw.githubusercontent.com/MathiasStadler/link_symbol_svg/refs/heads/main/link_symbol.svg"-->
<!-- Link sign - Don't Found a better way :-( - You know a better method? - **send me a email** -->
[1]: ./img/link_symbol.svg
<!-- keep the format -->
