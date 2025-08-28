<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ATIVA NAUTICA</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
            color: #1f2937;
        }
        .rating-button {
            transition: all 0.2s;
        }
        .rating-button.selected {
            @apply bg-green-500 text-white shadow-lg transform scale-110;
        }
        /* Estilo para a barra de rolagem da tabela */
        .custom-scrollbar::-webkit-scrollbar {
            width: 8px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background-color: #cbd5e1;
            border-radius: 4px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background-color: #f1f5e9;
        }
    </style>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
</head>
<body class="p-4 sm:p-8">

    <div class="max-w-6xl mx-auto bg-white rounded-2xl shadow-xl overflow-hidden p-6 sm:p-8">
        
        <h1 class="text-3xl sm:text-4xl font-bold text-center text-blue-800 mb-2">ATIVA NAUTICA - Nova Avaliação</h1>
        <p class="text-center text-gray-500 mb-6 sm:mb-8">Dashboard e formulário de avaliação.</p>
        
        <div class="flex flex-col sm:flex-row justify-center items-center gap-4 mb-6">
            <button onclick="checkPassword()" id="btnDashboard" class="w-full sm:w-auto bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-6 rounded-xl transition-all duration-200 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
                Ver Dashboard
            </button>
            <button onclick="togglePainel('formulario')" id="btnFormulario" class="w-full sm:w-auto bg-purple-600 hover:bg-purple-700 text-white font-bold py-3 px-6 rounded-xl transition-all duration-200 focus:outline-none focus:ring-2 focus:ring-purple-500 focus:ring-offset-2 hidden">
                Preencher Informações
            </button>
            <button onclick="exportarDashboardPDF()" id="btnExportar" class="w-full sm:w-auto bg-red-600 hover:bg-red-700 text-white font-bold py-3 px-6 rounded-xl transition-all duration-200 focus:outline-none focus:ring-2 focus:ring-red-500 focus:ring-offset-2 hidden">
                Exportar Dashboard (PDF)
            </button>
        </div>
        
        <div id="painelDashboard" class="hidden">
            
            <div class="mb-6 flex flex-col sm:flex-row gap-4">
                <input type="text" id="filtroAtendimento" placeholder="Filtrar por notas ou data..." class="flex-grow px-4 py-3 rounded-xl border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all duration-200" />
                <select id="filtroAtendente" class="w-full sm:w-auto px-4 py-3 rounded-xl border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all duration-200">
                    <option value="">Todos os Atendentes</option>
                    <option value="Leonardo">Leonardo</option>
                    <option value="Bruno">Bruno</option>
                    <option value="Alex">Alex</option>
                </select>
                <select id="filtroMes" class="w-full sm:w-auto px-4 py-3 rounded-xl border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all duration-200">
                    <option value="">Todos os Meses</option>
                </select>
            </div>
            
            <div id="conteudoParaPDF">
                <div class="p-6 bg-blue-100 rounded-2xl shadow-md border border-blue-200 mb-8 flex items-center justify-center space-x-4">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-12 w-12 text-blue-600" viewBox="0 0 24 24" fill="currentColor">
                        <path fill-rule="evenodd" d="M3.75 3v11.5a.75.75 0 01-1.5 0V3a.75.75 0 011.5 0zM12.75 3a.75.75 0 01-.75.75H7.5a.75.75 0 00-.75.75v6a.75.75 0 00.75.75h4.5a.75.75 0 01.75.75V21a.75.75 0 01-1.5 0v-5.25a.75.75 0 00-.75-.75h-4.5a.75.75 0 01-.75-.75V4.5a.75.75 0 01.75-.75H12a.75.75 0 01.75.75V6.75a.75.75 0 001.5 0V4.5a.75.75 0 01.75-.75H21a.75.75 0 01.75.75V9a.75.75 0 01-1.5 0V5.25a.75.75 0 00-.75-.75h-4.5a.75.75 0 01-.75-.75V3z" clip-rule="evenodd" />
                    </svg>
                    <div>
                        <h2 class="text-xl font-bold text-gray-700 mb-1">Média Geral do Almoxarifado</h2>
                        <span id="mediaAlmoxarifadoDisplay" class="text-5xl font-extrabold text-blue-600">--</span>
                    </div>
                </div>
                
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8 mb-8">
                    <div id="graficoGeralContainer" class="p-6 bg-white rounded-2xl shadow-md border border-gray-200">
                        <h2 class="text-xl font-bold text-center text-gray-700 mb-4">Média Geral por Critério</h2>
                        <div class="flex justify-center items-center h-64">
                            <canvas id="graficoGeral"></canvas>
                        </div>
                    </div>
                    <div id="graficoPorAtendenteContainer" class="p-6 bg-white rounded-2xl shadow-md border border-gray-200">
                        <h2 class="text-xl font-bold text-center text-gray-700 mb-4">Média de Notas por Atendente</h2>
                        <div class="flex justify-center items-center h-64">
                            <canvas id="graficoPorAtendente"></canvas>
                        </div>
                    </div>
                </div>

                <div id="atendenteGraficos" class="grid grid-cols-1 md:grid-cols-2 gap-8">
                </div>

                <div id="tabelaContainer" class="overflow-x-auto rounded-lg shadow-sm border border-gray-200 mt-8 custom-scrollbar">
                    <table class="min-w-full divide-y divide-gray-200">
                        <thead class="bg-blue-50 sticky top-0">
                            <tr>
                                <th class="px-4 py-3 text-left text-xs font-semibold text-blue-600 uppercase tracking-wider">
                                    Data
                                </th>
                                <th class="px-4 py-3 text-left text-xs font-semibold text-blue-600 uppercase tracking-wider">
                                    Nome Atendente
                                </th>
                                <th class="px-4 py-3 text-left text-xs font-semibold text-blue-600 uppercase tracking-wider">
                                    Tempo Atendimento
                                </th>
                                <th class="px-4 py-3 text-left text-xs font-semibold text-blue-600 uppercase tracking-wider">
                                    Pontuação
                                </th>
                                <th class="px-4 py-3 text-left text-xs font-semibold text-blue-600 uppercase tracking-wider">
                                    Média Notas (%)
                                </th>
                                <th class="px-4 py-3 text-left text-xs font-semibold text-blue-600 uppercase tracking-wider">
                                    Observações
                                </th>
                                <th class="px-4 py-3 text-center text-xs font-semibold text-blue-600 uppercase tracking-wider">
                                    Ações
                                </th>
                            </tr>
                        </thead>
                        <tbody id="tabelaDados" class="bg-white divide-y divide-gray-200 table-row-group">
                        </tbody>
                    </table>
                </div>
            </div>

            <div id="noDataMessage" class="hidden text-center mt-4 text-gray-500">
                Nenhum atendimento encontrado.
            </div>
        </div>

        <div id="painelFormulario" class="hidden">
            <h2 class="text-2xl font-bold text-center text-gray-700 mb-6">Nova Avaliação</h2>
            <form id="formularioAtendimento" class="space-y-6">
                <div>
                    <label for="nomeAtendente" class="block text-sm font-medium text-gray-700">Nome Atendente</label>
                    <select id="nomeAtendente" name="nomeAtendente" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-blue-500 focus:ring-blue-500" required>
                        <option value="" disabled selected>Selecione o atendente</option>
                        <option value="Leonardo">Leonardo</option>
                        <option value="Bruno">Bruno</option>
                        <option value="Alex">Alex</option>
                    </select>
                </div>
                <div>
                    <label for="tempoAtendimento" class="block text-sm font-medium text-gray-700">Tempo Atendimento</label>
                    <select id="tempoAtendimento" name="tempoAtendimento" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-blue-500 focus:ring-blue-500" required>
                        <option value="" disabled selected>Selecione a classificação</option>
                        <option value="Ótimo">🟢 Ótimo</option>
                        <option value="Bom">🟡 Bom</option>
                        <option value="Ruim">🔴 Ruim</option>
                    </select>
                </div>

                <div data-category="agilidade">
                    <label class="block text-sm font-medium text-gray-700 mb-2">Agilidade (1-10)</label>
                    <div class="flex flex-wrap gap-2">
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="1">1</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="2">2</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="3">3</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="4">4</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="5">5</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="6">6</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="7">7</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="8">8</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="9">9</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="10">10</button>
                    </div>
                </div>

                <div data-category="qualidade">
                    <label class="block text-sm font-medium text-gray-700 mb-2">Qualidade (1-10)</label>
                    <div class="flex flex-wrap gap-2">
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="1">1</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="2">2</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="3">3</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="4">4</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="5">5</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="6">6</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="7">7</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="8">8</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="9">9</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="10">10</button>
                    </div>
                </div>

                <div data-category="respeito">
                    <label class="block text-sm font-medium text-gray-700 mb-2">Respeito (1-10)</label>
                    <div class="flex flex-wrap gap-2">
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="1">1</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="2">2</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="3">3</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="4">4</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="5">5</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="6">6</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="7">7</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="8">8</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="9">9</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="10">10</button>
                    </div>
                </div>

                <div data-category="comunicacaoClara">
                    <label class="block text-sm font-medium text-gray-700 mb-2">Comunicação Clara (1-10)</label>
                    <div class="flex flex-wrap gap-2">
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="1">1</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="2">2</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="3">3</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="4">4</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="5">5</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="6">6</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="7">7</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="8">8</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="9">9</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="10">10</button>
                    </div>
                </div>

                <div data-category="satisfacao">
                    <label class="block text-sm font-medium text-gray-700 mb-2">Satisfação Geral (1-10)</label>
                    <div class="flex flex-wrap gap-2">
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="1">1</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="2">2</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="3">3</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="4">4</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="5">5</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="6">6</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="7">7</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="8">8</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="9">9</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="10">10</button>
                    </div>
                </div>

                <div data-category="limpeza">
                    <label class="block text-sm font-medium text-gray-700 mb-2">Limpeza (1-10)</label>
                    <div class="flex flex-wrap gap-2">
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="1">1</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="2">2</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="3">3</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="4">4</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="5">5</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="6">6</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="7">7</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="8">8</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="9">9</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="10">10</button>
                    </div>
                </div>

                <div data-category="organizacao">
                    <label class="block text-sm font-medium text-gray-700 mb-2">Organização (1-10)</label>
                    <div class="flex flex-wrap gap-2">
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="1">1</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="2">2</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="3">3</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="4">4</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="5">5</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="6">6</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="7">7</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="8">8</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="9">9</button>
                        <button type="button" class="rating-button w-9 h-9 flex items-center justify-center rounded-full border border-gray-300 bg-gray-100 hover:bg-gray-200" data-score="10">10</button>
                    </div>
                </div>

                <div>
                    <label for="observacoes" class="block text-sm font-medium text-gray-700">Observações</label>
                    <textarea id="observacoes" name="observacoes" rows="4" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-blue-500 focus:ring-blue-500"></textarea>
                </div>

                <button type="submit" class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-3 px-6 rounded-xl transition-all duration-200 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-offset-2">
                    Enviar Avaliação
                </button>
            </form>
            <div id="messageBox" class="hidden mt-4 p-4 rounded-md text-sm text-white font-medium text-center"></div>
        </div>
        
    </div>

    <script>
        // Dados simulados do back-end. Em um projeto real, seriam obtidos via API.
        let atendimentoData = [];

        // Obtém as referências aos elementos HTML
        const tabelaCorpo = document.getElementById('tabelaDados');
        const campoFiltro = document.getElementById('filtroAtendimento');
        const filtroAtendenteSelect = document.getElementById('filtroAtendente');
        const filtroMesSelect = document.getElementById('filtroMes');
        const noDataMessage = document.getElementById('noDataMessage');
        const graficoGeralCanvas = document.getElementById('graficoGeral');
        const graficoPorAtendenteCanvas = document.getElementById('graficoPorAtendente');
        const painelDashboard = document.getElementById('painelDashboard');
        const painelFormulario = document.getElementById('painelFormulario');
        const formulario = document.getElementById('formularioAtendimento');
        const messageBox = document.getElementById('messageBox');
        const mediaAlmoxarifadoDisplay = document.getElementById('mediaAlmoxarifadoDisplay');
        const btnDashboard = document.getElementById('btnDashboard');
        const btnFormulario = document.getElementById('btnFormulario');
        const btnExportar = document.getElementById('btnExportar');
        let meuGraficoGeral; // Variável para a instância do gráfico geral
        let meuGraficoPorAtendente; // Variável para o gráfico de atendente
        
        // Objeto para armazenar as notas selecionadas no formulário
        const ratings = {
            agilidade: null,
            qualidade: null,
            respeito: null,
            comunicacaoClara: null,
            satisfacao: null,
            limpeza: null,
            organizacao: null
        };
        
        // --- Funções de Lógica da Aplicação (Front-end) ---

        /**
         * Carrega os dados do servidor (simulado).
         */
        async function carregarDadosDoServidor() {
            // Em um projeto real, você faria uma requisição real:
            // const response = await fetch('/api/atendimentos');
            // const data = await response.json();
            // atendimentoData = data;
            
            // Simulação de dados do back-end:
            atendimentoData = JSON.parse(localStorage.getItem('atendimentos')) || [];
            
            atualizarDashboard();
        }

        /**
         * Envia um novo atendimento para o servidor (simulado).
         */
        async function enviarAtendimentoParaServidor(novoAtendimento) {
            // Em um projeto real, você faria uma requisição POST:
            // const response = await fetch('/api/atendimentos', {
            //     method: 'POST',
            //     headers: { 'Content-Type': 'application/json' },
            //     body: JSON.stringify(novoAtendimento)
            // });
            // if (response.ok) { ... }
            
            // Simulação de salvamento local:
            atendimentoData.push(novoAtendimento);
            localStorage.setItem('atendimentos', JSON.stringify(atendimentoData));
            
            showMessage('Avaliação enviada com sucesso!', 'bg-green-500');
            formulario.reset();
            resetRatings();
        }

        /**
         * Exclui um atendimento do array e atualiza o dashboard.
         * @param {number} index - O índice do item a ser excluído.
         */
        function excluirAtendimento(index) {
            if (confirm('Tem certeza que deseja excluir esta avaliação?')) {
                atendimentoData.splice(index, 1);
                localStorage.setItem('atendimentos', JSON.stringify(atendimentoData));
                atualizarDashboard();
            }
        }
        
        /**
         * Verifica a senha antes de exibir o dashboard.
         */
        function checkPassword() {
            const password = prompt("Por favor, digite a senha para acessar o Dashboard:");
            if (password === "Ativa123") {
                togglePainel('dashboard');
            } else {
                alert("Senha incorreta. Acesso negado.");
            }
        }

        /**
         * Alterna a visibilidade dos painéis e dos botões de navegação.
         * @param {string} painelId O ID do painel a ser exibido ('dashboard' ou 'formulario').
         */
        function togglePainel(painelId) {
            painelDashboard.classList.add('hidden');
            painelFormulario.classList.add('hidden');
            btnDashboard.classList.add('hidden');
            btnFormulario.classList.add('hidden');
            btnExportar.classList.add('hidden');

            if (painelId === 'dashboard') {
                painelDashboard.classList.remove('hidden');
                btnFormulario.classList.remove('hidden');
                btnExportar.classList.remove('hidden');
                carregarDadosDoServidor(); // Carrega os dados do servidor simulado
            } else if (painelId === 'formulario') {
                painelFormulario.classList.remove('hidden');
                btnDashboard.classList.remove('hidden');
            }
        }

        /**
         * Atualiza todo o dashboard com base nos dados mais recentes.
         */
        function atualizarDashboard() {
            const dadosFiltrados = filtrarDados();
            atualizarTabela(dadosFiltrados);
            atualizarKPIs(dadosFiltrados);
            atualizarGraficos(dadosFiltrados);
        }

        /**
         * Atualiza a tabela com base nos dados filtrados.
         * @param {Array} dadosFiltrados - O array de dados a ser exibido.
         */
        function atualizarTabela(dadosFiltrados) {
            tabelaCorpo.innerHTML = '';
            if (dadosFiltrados.length === 0) {
                noDataMessage.classList.remove('hidden');
                return;
            } else {
                noDataMessage.classList.add('hidden');
            }

            dadosFiltrados.forEach((item, index) => {
                const row = document.createElement('tr');
                row.className = 'hover:bg-gray-50';
                
                // Mapeia o item.pontuacao para um HTML legível
                const pontuacaoHTML = Object.entries(item.pontuacao)
                    .map(([criterio, nota]) => `
                        <div class="flex items-center space-x-2">
                            <span class="capitalize font-medium text-gray-600">${criterio}:</span>
                            <span class="font-bold text-gray-900">${nota}</span>
                        </div>
                    `)
                    .join('');

                const mediaFormatada = (item.media * 10).toFixed(2);
                
                row.innerHTML = `
                    <td class="px-4 py-3 whitespace-nowrap text-sm text-gray-500">${item.data}</td>
                    <td class="px-4 py-3 whitespace-nowrap text-sm font-medium text-gray-900">${item.nomeAtendente}</td>
                    <td class="px-4 py-3 whitespace-nowrap text-sm text-gray-500">${item.tempoAtendimento}</td>
                    <td class="px-4 py-3 text-sm text-gray-500">${pontuacaoHTML}</td>
                    <td class="px-4 py-3 whitespace-nowrap text-sm font-bold text-gray-900">${mediaFormatada}%</td>
                    <td class="px-4 py-3 text-sm text-gray-500">${item.observacoes || 'N/A'}</td>
                    <td class="px-4 py-3 whitespace-nowrap text-center text-sm font-medium">
                        <button onclick="excluirAtendimento(${index})" class="text-red-600 hover:text-red-900 transition-colors duration-200">
                            Excluir
                        </button>
                    </td>
                `;
                tabelaCorpo.appendChild(row);
            });
        }
        
        /**
         * Calcula a média geral do almoxarifado e atualiza o display.
         * @param {Array} dadosFiltrados - Os dados filtrados.
         */
        function atualizarKPIs(dadosFiltrados) {
            if (dadosFiltrados.length === 0) {
                mediaAlmoxarifadoDisplay.textContent = '--';
                return;
            }
            const somaMedias = dadosFiltrados.reduce((acc, curr) => acc + curr.media, 0);
            const mediaGeral = (somaMedias / dadosFiltrados.length) * 10;
            mediaAlmoxarifadoDisplay.textContent = `${mediaGeral.toFixed(2)}%`;
        }

        /**
         * Função principal para gerar ou atualizar todos os gráficos.
         * @param {Array} dadosFiltrados - O array de dados para plotar.
         */
        function atualizarGraficos(dadosFiltrados) {
            if (dadosFiltrados.length === 0) {
                if (meuGraficoGeral) meuGraficoGeral.destroy();
                if (meuGraficoPorAtendente) meuGraficoPorAtendente.destroy();
                document.getElementById('atendenteGraficos').innerHTML = '';
                return;
            }

            // Gráfico Geral por Critério (Radar)
            criarGraficoGeral(dadosFiltrados);
            
            // Gráfico de Média por Atendente (Barra)
            criarGraficoPorAtendente(dadosFiltrados);
            
            // Gráficos Individuais por Atendente (Linha)
            criarGraficosIndividuaisPorAtendente(dadosFiltrados);
        }

        /**
         * Cria ou atualiza o gráfico de radar com as médias gerais por critério.
         * @param {Array} dadosFiltrados - O array de dados filtrados.
         */
        function criarGraficoGeral(dadosFiltrados) {
            if (meuGraficoGeral) {
                meuGraficoGeral.destroy();
            }

            const criterios = Object.keys(ratings);
            const somaCriterios = criterios.reduce((acc, key) => {
                acc[key] = dadosFiltrados.reduce((sum, item) => sum + (item.pontuacao[key] || 0), 0);
                return acc;
            }, {});
            
            const medias = criterios.map(key => dadosFiltrados.length > 0 ? (somaCriterios[key] / dadosFiltrados.length) : 0);
            
            meuGraficoGeral = new Chart(graficoGeralCanvas, {
                type: 'radar',
                data: {
                    labels: criterios.map(c => c.replace(/([A-Z])/g, ' $1').trim()),
                    datasets: [{
                        label: 'Média de Notas',
                        data: medias,
                        backgroundColor: 'rgba(54, 162, 235, 0.2)',
                        borderColor: 'rgb(54, 162, 235)',
                        borderWidth: 2,
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        r: {
                            angleLines: { display: false },
                            suggestedMin: 0,
                            suggestedMax: 10,
                            ticks: { stepSize: 1 }
                        }
                    },
                    plugins: {
                        legend: { display: false }
                    }
                }
            });
        }
        
        /**
         * Cria ou atualiza o gráfico de barras com a média de notas por atendente.
         * @param {Array} dadosFiltrados - O array de dados filtrados.
         */
        function criarGraficoPorAtendente(dadosFiltrados) {
            if (meuGraficoPorAtendente) {
                meuGraficoPorAtendente.destroy();
            }

            const mediasPorAtendente = calcularMediasPorAtendente(dadosFiltrados);
            const atendentes = Object.keys(mediasPorAtendente);
            const medias = atendentes.map(atendente => mediasPorAtendente[atendente].mediaGeral);

            meuGraficoPorAtendente = new Chart(graficoPorAtendenteCanvas, {
                type: 'bar',
                data: {
                    labels: atendentes,
                    datasets: [{
                        label: 'Média de Notas',
                        data: medias,
                        backgroundColor: [
                            'rgba(255, 99, 132, 0.6)', 'rgba(54, 162, 235, 0.6)', 'rgba(255, 206, 86, 0.6)'
                        ],
                        borderColor: [
                            'rgba(255, 99, 132, 1)', 'rgba(54, 162, 235, 1)', 'rgba(255, 206, 86, 1)'
                        ],
                        borderWidth: 1
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        y: {
                            beginAtZero: true,
                            max: 10
                        }
                    },
                    plugins: {
                        legend: { display: false }
                    }
                }
            });
        }

        /**
         * Cria gráficos de linha individuais para cada atendente.
         * @param {Array} dadosFiltrados - O array de dados filtrados.
         */
        function criarGraficosIndividuaisPorAtendente(dadosFiltrados) {
            const atendenteGraficosDiv = document.getElementById('atendenteGraficos');
            atendenteGraficosDiv.innerHTML = '';
            
            const atendentes = [...new Set(dadosFiltrados.map(item => item.nomeAtendente))];

            atendentes.forEach(atendente => {
                const atendimentosDoAtendente = dadosFiltrados.filter(item => item.nomeAtendente === atendente);
                
                const container = document.createElement('div');
                container.className = "p-6 bg-white rounded-2xl shadow-md border border-gray-200";
                
                container.innerHTML = `
                    <h2 class="text-xl font-bold text-center text-gray-700 mb-4">Média de Notas de ${atendente}</h2>
                    <div class="flex justify-center items-center h-64">
                        <canvas id="grafico-${atendente.replace(/\s+/g, '')}"></canvas>
                    </div>
                `;
                atendenteGraficosDiv.appendChild(container);

                const canvas = document.getElementById(`grafico-${atendente.replace(/\s+/g, '')}`);
                
                const labels = atendimentosDoAtendente.map(item => item.data);
                const medias = atendimentosDoAtendente.map(item => (item.media * 10));

                new Chart(canvas, {
                    type: 'line',
                    data: {
                        labels: labels,
                        datasets: [{
                            label: `Média de ${atendente}`,
                            data: medias,
                            borderColor: 'rgb(75, 192, 192)',
                            tension: 0.1
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        scales: {
                            y: {
                                beginAtZero: true,
                                max: 10
                            }
                        },
                        plugins: {
                            legend: { display: false }
                        }
                    }
                });
            });
        }
        
        /**
         * Calcula a média de cada atendente.
         * @param {Array} dados - O array de dados.
         * @returns {Object} Um objeto com as médias de cada atendente.
         */
        function calcularMediasPorAtendente(dados) {
            const medias = {};
            const atendentes = [...new Set(dados.map(item => item.nomeAtendente))];

            atendentes.forEach(atendente => {
                const atendimentos = dados.filter(item => item.nomeAtendente === atendente);
                const somaMedias = atendimentos.reduce((acc, curr) => acc + curr.media, 0);
                const mediaGeral = (somaMedias / atendimentos.length) * 10;
                medias[atendente] = {
                    mediaGeral: mediaGeral.toFixed(2),
                    count: atendimentos.length
                };
            });

            return medias;
        }

        /**
         * Filtra os dados com base nos critérios de seleção.
         * @returns {Array} O array de dados filtrados.
         */
        function filtrarDados() {
            const textoFiltro = campoFiltro.value.toLowerCase().trim();
            const atendenteFiltro = filtroAtendenteSelect.value;
            const mesFiltro = filtroMesSelect.value;
            
            return atendimentoData.filter(item => {
                const data = new Date(item.data.split('/').reverse().join('-'));
                const mes = data.getMonth() + 1;
                const textoMatch = JSON.stringify(item).toLowerCase().includes(textoFiltro);
                const atendenteMatch = !atendenteFiltro || item.nomeAtendente === atendenteFiltro;
                const mesMatch = !mesFiltro || mes.toString() === mesFiltro;
                return textoMatch && atendenteMatch && mesMatch;
            }).sort((a, b) => new Date(b.data.split('/').reverse().join('-')) - new Date(a.data.split('/').reverse().join('-')));
        }
        
        /**
         * Exibe uma mensagem na tela por um curto período de tempo.
         * @param {string} message A mensagem a ser exibida.
         * @param {string} colorClass A classe de cor do Tailwind CSS.
         */
        function showMessage(message, colorClass) {
            messageBox.textContent = message;
            messageBox.className = `block mt-4 p-4 rounded-md text-sm text-white font-medium text-center ${colorClass}`;
            setTimeout(() => {
                messageBox.classList.add('hidden');
            }, 3000);
        }

        /**
         * Reseta as notas selecionadas no formulário.
         */
        function resetRatings() {
            for (const key in ratings) {
                ratings[key] = null;
            }
            document.querySelectorAll('.rating-button').forEach(btn => btn.classList.remove('selected'));
        }

        /**
         * Exporta o dashboard como um arquivo PDF.
         */
        function exportarDashboardPDF() {
            const { jsPDF } = window.jspdf;
            const element = document.getElementById('conteudoParaPDF');
            
            html2canvas(element, {
                scale: 2, // Aumenta a resolução para maior qualidade
                useCORS: true,
            }).then(canvas => {
                const imgData = canvas.toDataURL('image/png');
                const pdf = new jsPDF('p', 'mm', 'a4');
                const imgProps = pdf.getImageProperties(imgData);
                const pdfWidth = pdf.internal.pageSize.getWidth();
                const pdfHeight = (imgProps.height * pdfWidth) / imgProps.width;
                
                pdf.addImage(imgData, 'PNG', 0, 0, pdfWidth, pdfHeight);
                pdf.save('dashboard-ativa-nautica.pdf');
            });
        }
        
        // --- Eventos e Inicialização ---

        // Evento de envio do formulário
        formulario.addEventListener('submit', async function(event) {
            event.preventDefault();
            
            const nomeAtendente = document.getElementById('nomeAtendente').value;
            const tempoAtendimento = document.getElementById('tempoAtendimento').value;
            const observacoes = document.getElementById('observacoes').value;
            
            const pontuacoes = Object.values(ratings).filter(score => score !== null);
            
            if (pontuacoes.length !== Object.keys(ratings).length) {
                showMessage('Por favor, avalie todos os critérios de 1 a 10.', 'bg-red-500');
                return;
            }

            const mediaPontuacao = pontuacoes.reduce((acc, curr) => acc + curr, 0) / pontuacoes.length;
            
            const novoAtendimento = {
                data: new Date().toLocaleDateString('pt-BR'),
                nomeAtendente,
                tempoAtendimento,
                pontuacao: ratings,
                media: mediaPontuacao,
                observacoes
            };

            await enviarAtendimentoParaServidor(novoAtendimento);
        });

        // Eventos para os botões de nota
        document.querySelectorAll('.rating-button').forEach(button => {
            button.addEventListener('click', () => {
                const category = button.closest('[data-category]').dataset.category;
                const score = parseInt(button.dataset.score);
                
                // Remove a seleção dos outros botões da mesma categoria
                button.parentNode.querySelectorAll('.rating-button').forEach(btn => btn.classList.remove('selected'));
                
                // Seleciona o botão clicado
                button.classList.add('selected');
                ratings[category] = score;
            });
        });
        
        // Eventos para os filtros
        campoFiltro.addEventListener('input', atualizarDashboard);
        filtroAtendenteSelect.addEventListener('change', atualizarDashboard);
        filtroMesSelect.addEventListener('change', atualizarDashboard);

        // Preenche o filtro de meses
        function preencherFiltroMeses() {
            const meses = [
                'Janeiro', 'Fevereiro', 'Março', 'Abril', 'Maio', 'Junho',
                'Julho', 'Agosto', 'Setembro', 'Outubro', 'Novembro', 'Dezembro'
            ];
            const mesAtual = new Date().getMonth();
            meses.forEach((mes, index) => {
                const option = document.createElement('option');
                option.value = index + 1;
                option.textContent = mes;
                filtroMesSelect.appendChild(option);
            });
            filtroMesSelect.value = mesAtual + 1;
        }

        preencherFiltroMeses();
        
        // Inicia a aplicação mostrando o painel de formulário por padrão
        togglePainel('formulario');

    </script>
</body>
</html>
