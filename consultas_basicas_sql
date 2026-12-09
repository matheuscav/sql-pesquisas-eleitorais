-- 1. Quais anos existem na base?
SELECT DISTINCT ano
FROM `basedosdados.br_poder360_pesquisas.microdados`
ORDER BY ano;

-- 2. Quais institutos fizeram pesquisas no DF?
SELECT DISTINCT instituto
FROM `basedosdados.br_poder360_pesquisas.microdados`
WHERE sigla_uf = 'DF'
ORDER BY instituto;

-- 3. Quais são as 20 pesquisas mais recentes?
SELECT DISTINCT id_pesquisa, data, instituto, cargo, sigla_uf
FROM `basedosdados.br_poder360_pesquisas.microdados`
ORDER BY data DESC
LIMIT 20;

-- 4. Quais cargos aparecem em 2022?
SELECT DISTINCT cargo
FROM `basedosdados.br_poder360_pesquisas.microdados`
WHERE ano = 2022
ORDER BY cargo;
