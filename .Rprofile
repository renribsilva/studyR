# ==============================================================================
# CONFIGURAÇÃO DO AMBIENTE - PROJETO ENEM
# ==============================================================================

# 1. Definição do Diretório de Trabalho
# ------------------------------------------------------------------------------
setwd("~/Área de trabalho/DEV/R/studyR")

# 2. Gerenciamento de Pacotes
# ------------------------------------------------------------------------------
pacotes_necessarios <- c(
  "nome_do_pacote"
)

# Identifica pacotes que não estão instalados
faltantes <- pacotes_necessarios[!(pacotes_necessarios %in% utils::installed.packages()[, "Package"])]

# Verifica se há pendências e exibe erro amigável
if (length(faltantes) > 0) {
  stop(paste0(
    "\n", strrep("!", 60), "\n",
    " ❌ ERRO: PACOTES NÃO ENCONTRADOS!\n",
    strrep("-", 60), "\n",
    " Os seguintes pacotes precisam ser instalados:\n",
    paste("- ", faltantes, collapse = "\n"),
    "\n\n 👉 Feche o projeto e execute a instalação em /PACKAGES/installed_packages.R dos seguintes pacotes:\n",
    paste0("'", faltantes, "'", collapse = ", "), "))\n",
    strrep("!", 60), "\n"
  ), call. = FALSE)
}

# Carregamento silencioso dos pacotes
invisible(
  suppressPackageStartupMessages(
    lapply(pacotes_necessarios, library, character.only = TRUE)))

# Carregamento de pacotes locais
if (interactive()) {
  # Procura por arquivos DESCRIPTION em subpastas (nível 1)
  desc_files <- list.files(pattern = "^DESCRIPTION$", recursive = TRUE, full.names = TRUE)
  
  if (length(desc_files) > 0) {
    # Pega o diretório do primeiro pacote encontrado
    pkg_path <- dirname(desc_files[1])
    
    if (requireNamespace("pkgload", quietly = TRUE)) {
      pkgload::load_all(pkg_path)
      message(sprintf("📦 Pacote detectado e carregado em: %s", pkg_path))
    }
  }
}

# 3. Mensagens de Status (Visual Formatado)
# ------------------------------------------------------------------------------
message("\n", strrep("=", 70))
message("  🚀 PROJETO: ", basename(getwd()))
message("  📂 DIRETÓRIO: ", getwd())
message(strrep("-", 70))
message("  📦 PACOTES CARREGADOS:")

# Filtra para mostrar apenas o que está no vetor 'pacotes_necessarios'
message("  ", paste(intersect(pacotes_necessarios, 
                              gsub("^package:", "", grep("^package:", search(), value = TRUE))),
                    collapse = " • "))

message(strrep("=", 70), "\n")

# Remove os objetos para manter o ambiente limpo
rm(pacotes_necessarios, faltantes)
