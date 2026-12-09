# Extintores
Acompanhamento de extintores
// Dados iniciais realistas para indústria moveleira em conformidade ABNT / CBMSC function criarDadosIniciais() { const base = hojeISO(); const empresaInicial = { id: 'EMP-001', razaoSocial: 'Móveis Serra Alta Ltda.', cnpj: '12.345.678/0001-90', municipioUf: 'São José do Cedro - SC', projetoPreventivoCbmsc: 'PPCI / CBMSC Nº 2024-08492-SC', responsavelTecnico: 'Eng. Seg. Trab. Ricardo Almeida — CREA-SC 098765-4', empresaManutencaoCredenciada: 'ExtinSul Prevenção e Recargas Ltda. — Reg. INMETRO / CBMSC', }; return { empresaAtivaId: empresaInicial.id, empresas: [empresaInicial], empresa: { ...empresaInicial }, setores: [...SETORES_PADRAO], extintores: [ { id: 'EXT-001', empresaId: empresaInicial.id, codigo: 'EXT-001', // ... existing ... --> { id: 'EXT-002', empresaId: empresaInicial.id, codigo: 'EXT-002', // ... existing ... --> { id: 'EXT-003', empresaId: empresaInicial.id, codigo: 'EXT-003', // ... existing ... --> { id: 'EXT-004', empresaId: empresaInicial.id, codigo: 'EXT-004', // ... existing ... --> { id: 'EXT-005', empresaId: empresaInicial.id, codigo: 'EXT-005', // ... existing ... --> vistorias: [ { id: 'VST-101', empresaId: empresaInicial.id, extintorId: 'EXT-001', // ... existing ... --> { id: 'VST-102', empresaId: empresaInicial.id, extintorId: 'EXT-003', // ... existing ... --> ], }; } function criarEmpresaVazia(numero = 1) { return { id: `EMP-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`, razaoSocial: `Nova Unidade Moveleira ${numero}`, cnpj: '', municipioUf: 'São José do Cedro - SC', projetoPreventivoCbmsc: '', responsavelTecnico: '', empresaManutencaoCredenciada: '', }; } // Conversão e compressão leve de imagem para manter localStorage estável // ... existing ... --> const [dados, setDados] = useState(() => { try { const salvo = localStorage.getItem(STORAGE_KEY); if (salvo) { const parsed = JSON.parse(salvo); if (parsed && Array.isArray(parsed.extintores)) { const padrao = criarDadosIniciais(); const listaEmpresas = Array.isArray(parsed.empresas) && parsed.empresas.length > 0 ? parsed.empresas.map((emp, idx) => ({ ...criarEmpresaVazia(idx + 1), ...(parsed.empresa || {}), ...emp, id: emp.id || `EMP-SALVO-${idx + 1}`, })) : [ { ...padrao.empresas[0], ...(parsed.empresa || {}), id: parsed.empresa?.id || padrao.empresas[0].id, }, ]; const ativaId = listaEmpresas.some((e) => e.id === parsed.empresaAtivaId) ? parsed.empresaAtivaId : listaEmpresas[0].id; const ativaObj = listaEmpresas.find((e) => e.id === ativaId) || listaEmpresas[0]; return { ...padrao, ...parsed, empresas: listaEmpresas, empresaAtivaId: ativaId, empresa: { ...ativaObj }, setores: Array.isArray(parsed.setores) && parsed.setores.length > 0 ? parsed.setores : [...SETORES_PADRAO], }; } } } catch (e) { // Fallback para dados iniciais } return criarDadosIniciais(); }); const [abaAtiva, setAbaAtiva] = useState('painel'); const [busca, setBusca] = useState(''); const [filtroSetor, setFiltroSetor] = useState('TODOS'); const [filtroStatus, setFiltroStatus] = useState('TODOS'); const [mensagemToast, setMensagemToast] = useState(''); const [novaEmpresaForm, setNovaEmpresaForm] = useState(() => ({ razaoSocial: '', cnpj: '', municipioUf: 'São José do Cedro - SC', projetoPreventivoCbmsc: '', responsavelTecnico: '', empresaManutencaoCredenciada: '', })); const [confirmarExcluirEmpresaId, setConfirmarExcluirEmpresaId] = useState(null); // Modal de cadastro / edição de extintor // ... existing ... --> setVistoriaExtintorId(''); setFiltroSetor('TODOS'); setFiltroStatus('TODOS'); setBusca(''); setConfirmarExcluirEmpresaId(null); notificar('Dados de exemplo restaurados em conformidade com ABNT e CBMSC.'); } const empresaAtual = useMemo(() => { const lista = Array.isArray(dados.empresas) && dados.empresas.length > 0 ? dados.empresas : [dados.empresa]; return lista.find((e) => e.id === dados.empresaAtivaId) || lista[0] || criarDadosIniciais().empresas[0]; }, [dados.empresas, dados.empresaAtivaId, dados.empresa]); function selecionarEmpresaAtiva(id) { setDados((prev) => { const lista = Array.isArray(prev.empresas) ? prev.empresas : []; const encontrada = lista.find((e) => e.id === id); if (!encontrada) return prev; return { ...prev, empresaAtivaId: encontrada.id, empresa: { ...encontrada }, }; }); setConfirmarExcluirEmpresaId(null); } function atualizarCampoEmpresaAtiva(campo, valor) { setDados((prev) => { const lista = Array.isArray(prev.empresas) && prev.empresas.length > 0 ? prev.empresas : [prev.empresa]; const alvoId = prev.empresaAtivaId || lista[0]?.id; const novaLista = lista.map((emp) => (emp.id === alvoId ? { ...emp, [campo]: valor } : emp)); const atualizado = novaLista.find((emp) => emp.id === alvoId) || { ...prev.empresa, [campo]: valor }; return { ...prev, empresaAtivaId: alvoId, empresas: novaLista, empresa: { ...atualizado }, }; }); } function handleIncluirNovaEmpresa(e) { e.preventDefault(); const nomeLimpo = (novaEmpresaForm.razaoSocial || '').trim(); if (!nomeLimpo) { notificar('Informe a Razão Social / Nome da nova empresa.'); return; } const nova = { id: `EMP-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`, razaoSocial: nomeLimpo, cnpj: (novaEmpresaForm.cnpj || '').trim(), municipioUf: (novaEmpresaForm.municipioUf || '').trim() || 'São José do Cedro - SC', projetoPreventivoCbmsc: (novaEmpresaForm.projetoPreventivoCbmsc || '').trim(), responsavelTecnico: (novaEmpresaForm.responsavelTecnico || '').trim(), empresaManutencaoCredenciada: (novaEmpresaForm.empresaManutencaoCredenciada || '').trim(), }; setDados((prev) => { const listaAtual = Array.isArray(prev.empresas) ? prev.empresas : [prev.empresa].filter(Boolean); return { ...prev, empresas: [...listaAtual, nova], empresaAtivaId: nova.id, empresa: { ...nova }, }; }); setNovaEmpresaForm({ razaoSocial: '', cnpj: '', municipioUf: 'São José do Cedro - SC', projetoPreventivoCbmsc: '', responsavelTecnico: '', empresaManutencaoCredenciada: '', }); notificar(`Empresa "${nova.razaoSocial}" incluída e selecionada.`); } function excluirEmpresa(id) { setDados((prev) => { const listaAtual = Array.isArray(prev.empresas) ? prev.empresas : []; if (listaAtual.length <= 1) { notificar('É necessário manter ao menos uma empresa registrada.'); return prev; } const removida = listaAtual.find((e) => e.id === id); const restante = listaAtual.filter((e) => e.id !== id); const novoAtivoId = prev.empresaAtivaId === id ? restante[0].id : prev.empresaAtivaId; const novoAtivo = restante.find((e) => e.id === novoAtivoId) || restante[0]; notificar(`Empresa "${removida?.razaoSocial || 'selecionada'}" excluída do registro.`); return { ...prev, empresas: restante, empresaAtivaId: novoAtivo.id, empresa: { ...novoAtivo }, }; }); setConfirmarExcluirEmpresaId(null); } // Exporta backup completo em arquivo JSON // ... existing ... --> const setoresUnificados = Array.from( new Set([...padrao.setores, ...setoresImportados, ...setoresDosExtintores]) ); const empresasImportadas = Array.isArray(fonte.empresas) && fonte.empresas.length > 0 ? fonte.empresas.map((emp, idx) => ({ ...criarEmpresaVazia(idx + 1), ...(fonte.empresa || {}), ...emp, id: emp.id || `EMP-IMP-${Date.now()}-${idx}`, })) : [ { ...padrao.empresas[0], ...(fonte.empresa || {}), id: fonte.empresa?.id || padrao.empresas[0].id, }, ]; const ativaId = empresasImportadas.some((e) => e.id === fonte.empresaAtivaId) ? fonte.empresaAtivaId : empresasImportadas[0].id; const ativaObj = empresasImportadas.find((e) => e.id === ativaId) || empresasImportadas[0]; return { empresaAtivaId: ativaId, empresas: empresasImportadas, empresa: { ...ativaObj }, setores: setoresUnificados.length > 0 ? setoresUnificados : padrao.setores, // ... existing ... --> if (modoImportacaoBackup === 'mesclar') { setDados((prev) => { const mapaExt = new Map(prev.extintores.map((item) => [item.id, item])); importado.extintores.forEach((item) => { mapaExt.set(item.id, item); }); const mapaVst = new Map(prev.vistorias.map((item) => [item.id, item])); importado.vistorias.forEach((item) => { mapaVst.set(item.id, item); }); const listaAnterior = Array.isArray(prev.empresas) ? prev.empresas : [prev.empresa].filter(Boolean); const mapaEmp = new Map(listaAnterior.map((item) => [item.id, item])); (importado.empresas || []).forEach((item) => { mapaEmp.set(item.id, item); }); const empresasMescladas = Array.from(mapaEmp.values()); const ativaFinal = empresasMescladas.find((e) => e.id === importado.empresaAtivaId) || empresasMescladas.find((e) => e.id === prev.empresaAtivaId) || empresasMescladas[0]; return { empresaAtivaId: ativaFinal.id, empresas: empresasMescladas, empresa: { ...ativaFinal }, setores: Array.from(new Set([...prev.setores, ...importado.setores])), extintores: Array.from(mapaExt.values()), vistorias: Array.from(mapaVst.values()), }; }); // ... existing ... -->
{empresaAtual.razaoSocial} • {empresaAtual.municipioUf} • {empresaAtual.projetoPreventivoCbmsc}

{dados.empresas && dados.empresas.length > 0 && ( 
{emp.razaoSocial}
 )} {eventoInstalacao && ( {/* Dados da planta, CBMSC e normas brasileiras */}
Registro de Empresas & Conformidade CBMSC / ABNT
Inclua, selecione, edite ou exclua empresas cadastradas e configure os dados exibidos nos relatórios impressos

{/* Lista de empresas registradas com seleção e exclusão */}
Empresas Registradas ({dados.empresas.length}) Clique para selecionar a empresa ativa
{dados.empresas.map((emp) => { const selecionada = emp.id === empresaAtual.id; const confirmandoExclusao = confirmarExcluirEmpresaId === emp.id; return (
selecionarEmpresaAtiva(emp.id)} className="text-left flex-1 min-w-0" >
{emp.razaoSocial} {selecionada && ( Ativa )}
{emp.cnpj ? `CNPJ: ${emp.cnpj} • ` : ''} {emp.municipioUf || 'Sem município'} {emp.projetoPreventivoCbmsc ? ` • ${emp.projetoPreventivoCbmsc}` : ''}

{!selecionada && ( selecionarEmpresaAtiva(emp.id)} className="px-2.5 py-1 rounded-lg border border-slate-300 bg-white hover:bg-slate-100 text-xs font-semibold text-slate-700" > Selecionar )} {dados.empresas.length > 1 && ( confirmandoExclusao ? (
excluirEmpresa(emp.id)} className="px-2.5 py-1 rounded-lg bg-red-600 hover:bg-red-700 text-white text-xs font-bold" > Confirmar setConfirmarExcluirEmpresaId(null)} className="px-2 py-1 rounded-lg border border-slate-300 bg-white text-slate-700 text-xs font-semibold" > Cancelar
) : ( setConfirmarExcluirEmpresaId(emp.id)} className="px-2.5 py-1 rounded-lg border border-red-200 bg-red-50/60 hover:bg-red-100 text-red-700 text-xs font-semibold" > Excluir ) )}
); })} {/* Edição da empresa selecionada */}
Dados da Empresa Selecionada: {empresaAtual.razaoSocial}
Razão Social 
{empresaAtual.razaoSocial
 atualizarCampoEmpresaAtiva('razaoSocial', e.target.value)} className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
CNPJ 
{empresaAtual.cnpj
 atualizarCampoEmpresaAtiva('cnpj', e.target.value)} className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
Município / UF 
{empresaAtual.municipioUf
 atualizarCampoEmpresaAtiva('municipioUf', e.target.value)} className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
Projeto / Processo CBMSC 
{empresaAtual.projetoPreventivoCbmsc
 atualizarCampoEmpresaAtiva('projetoPreventivoCbmsc', e.target.value)} className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
Responsável Técnico / Segurança do Trabalho 
{empresaAtual.responsavelTecnico
 atualizarCampoEmpresaAtiva('responsavelTecnico', e.target.value)} className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
Empresa Credenciada de Manutenção / Recarga (INMETRO / CBMSC) 
{empresaAtual.empresaManutencaoCredenciada
 atualizarCampoEmpresaAtiva('empresaManutencaoCredenciada', e.target.value)} className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
{/* Formulário para incluir nova empresa */}
+ Incluir Nova Empresa
Razão Social * 
{novaEmpresaForm.razaoSocial}
 setNovaEmpresaForm((prev) => ({ ...prev, razaoSocial: e.target.value }))} placeholder="Ex.: Móveis Pinheiro Ltda." className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white" />
CNPJ 
{novaEmpresaForm.cnpj}
 setNovaEmpresaForm((prev) => ({ ...prev, cnpj: e.target.value }))} placeholder="00.000.000/0001-00" className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white" />
Município / UF 
{novaEmpresaForm.municipioUf}
 setNovaEmpresaForm((prev) => ({ ...prev, municipioUf: e.target.value }))} className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white" />
Projeto / Processo CBMSC 
{novaEmpresaForm.projetoPreventivoCbmsc}
 setNovaEmpresaForm((prev) => ({ ...prev, projetoPreventivoCbmsc: e.target.value })) } placeholder="PPCI / CBMSC Nº..." className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white" />
Responsável Técnico / Segurança do Trabalho 
{novaEmpresaForm.responsavelTecnico}
 setNovaEmpresaForm((prev) => ({ ...prev, responsavelTecnico: e.target.value })) } className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white" />
Empresa Credenciada de Manutenção / Recarga 
{novaEmpresaForm.empresaManutencaoCredenciada}
 setNovaEmpresaForm((prev) => ({ ...prev, empresaManutencaoCredenciada: e.target.value, })) } className="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white" />
+ Incluir Empresa
// ... existing ... -->
{empresaAtual.razaoSocial} • CNPJ: {empresaAtual.cnpj} • {empresaAtual.municipioUf}

{empresaAtual.projetoPreventivoCbmsc} • Resp.: {empresaAtual.responsavelTecnico}

// ... existing ... --> {/* Campo de assinatura para impressão */}
{empresaAtual.responsavelTecnico}

Responsável Técnico / Segurança do Trabalho

{empresaAtual.empresaManutencaoCredenciada}

Empresa Credenciada / Vistoria e Manutenção

)}
