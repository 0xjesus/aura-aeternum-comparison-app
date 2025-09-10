<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Model Arena</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
    <script src="https://unpkg.com/axios/dist/axios.min.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap');
        
        * {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
        }

        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        
        ::-webkit-scrollbar-track {
            background: rgba(0, 0, 0, 0.1);
            border-radius: 10px;
        }
        
        ::-webkit-scrollbar-thumb {
            background: linear-gradient(135deg, #3B82F6, #8B5CF6);
            border-radius: 10px;
        }

        /* Animations */
        @keyframes shimmer {
            0% { background-position: -200% 0; }
            100% { background-position: 200% 0; }
        }

        @keyframes pulse-glow {
            0%, 100% { opacity: 0.8; }
            50% { opacity: 1; }
        }

        @keyframes slide-up {
            from { transform: translateY(10px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }

        @keyframes gradient-shift {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .shimmer {
            background: linear-gradient(90deg, transparent 0%, rgba(255,255,255,0.1) 50%, transparent 100%);
            background-size: 200% 100%;
            animation: shimmer 2s infinite;
        }

        .gradient-animated {
            background: linear-gradient(-45deg, #3B82F6, #8B5CF6, #EC4899, #F59E0B);
            background-size: 400% 400%;
            animation: gradient-shift 10s ease infinite;
        }

        .slide-up {
            animation: slide-up 0.3s ease-out;
        }

        .glow-text {
            text-shadow: 0 0 30px rgba(59, 130, 246, 0.5);
        }

        .glass {
            background: rgba(17, 24, 39, 0.8);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(59, 130, 246, 0.2);
        }

        .chain-step {
            transition: all 0.3s ease;
        }

        .chain-step:hover {
            transform: translateX(4px);
            background: rgba(59, 130, 246, 0.15);
        }
    </style>
</head>
<body class="bg-gray-900 min-h-screen">
    <div id="app">
        <!-- Header -->
        <div class="relative overflow-hidden">
            <div class="absolute inset-0 gradient-animated opacity-20"></div>
            <div class="relative z-10 text-center py-12">
                <h1 class="text-6xl font-black bg-gradient-to-r from-blue-400 via-purple-500 to-pink-500 bg-clip-text text-transparent glow-text">
                    ⚡ AI Model Arena
                </h1>
                <p class="text-gray-400 text-lg mt-3">Chain-of-Thought Analysis & Model Comparison</p>
            </div>
        </div>

        <!-- Main Container -->
        <div class="max-w-7xl mx-auto px-6 pb-12">
            <!-- Input Section -->
            <div class="glass rounded-2xl p-8 mb-8">
                <!-- Prompt Selection -->
                <div class="grid md:grid-cols-3 gap-6 mb-6">
                    <div class="md:col-span-2">
                        <label class="block text-gray-300 text-sm font-semibold mb-3">
                            🎯 Quick Prompts
                        </label>
                        <select v-model="selectedPrompt" 
                                class="w-full bg-gray-800 text-gray-200 rounded-xl px-4 py-3 border border-gray-700 focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20 transition-all">
                            <option v-for="(prompt, key) in prompts" :key="key" :value="key">
                                {{ key }}
                            </option>
                        </select>
                    </div>
                    
                    <div class="flex items-end">
                        <button @click="useCustom = !useCustom"
                                :class="['w-full py-3 px-6 rounded-xl font-semibold transition-all', 
                                         useCustom ? 'bg-purple-600 hover:bg-purple-700' : 'bg-gray-700 hover:bg-gray-600']">
                            {{ useCustom ? '✓ Using Custom' : 'Use Custom' }}
                        </button>
                    </div>
                </div>

                <!-- Custom Prompt -->
                <div v-if="useCustom" class="mb-6 slide-up">
                    <label class="block text-gray-300 text-sm font-semibold mb-3">
                        ✍️ Custom Prompt
                    </label>
                    <textarea v-model="customPrompt"
                              rows="3"
                              placeholder="Enter your custom prompt here..."
                              class="w-full bg-gray-800 text-gray-200 rounded-xl px-4 py-3 border border-gray-700 focus:border-purple-500 focus:ring-2 focus:ring-purple-500/20 transition-all resize-none">
                    </textarea>
                </div>

                <!-- Parameters -->
                <div class="grid md:grid-cols-2 gap-6 mb-8">
                    <div>
                        <label class="block text-gray-300 text-sm font-semibold mb-3">
                            🌡️ Temperature: {{ temperature }}
                        </label>
                        <input type="range" v-model="temperature" 
                               min="0.1" max="1" step="0.1"
                               class="w-full accent-purple-600">
                    </div>
                    
                    <div>
                        <label class="block text-gray-300 text-sm font-semibold mb-3">
                            📊 Max Tokens: {{ maxTokens }}
                        </label>
                        <input type="range" v-model="maxTokens" 
                               min="400" max="1500" step="100"
                               class="w-full accent-purple-600">
                    </div>
                </div>

                <!-- Generate Button -->
                <button @click="generateComparison"
                        :disabled="loading"
                        class="w-full py-4 px-8 bg-gradient-to-r from-blue-600 to-purple-600 hover:from-blue-700 hover:to-purple-700 text-white font-bold text-lg rounded-xl shadow-lg hover:shadow-xl transform hover:-translate-y-0.5 transition-all disabled:opacity-50 disabled:cursor-not-allowed">
                    <span v-if="!loading" class="flex items-center justify-center gap-3">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
                        </svg>
                        Generate Comparison
                    </span>
                    <span v-else class="flex items-center justify-center gap-3">
                        <svg class="animate-spin h-6 w-6" fill="none" viewBox="0 0 24 24">
                            <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                            <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                        </svg>
                        {{ status }}
                    </span>
                </button>
            </div>

            <!-- Status Bar -->
            <div v-if="status" class="mb-8 slide-up">
                <div class="bg-gradient-to-r from-green-600 to-blue-600 text-white px-6 py-3 rounded-full text-center font-semibold shadow-lg">
                    {{ status }}
                </div>
            </div>

            <!-- Results Grid -->
            <div v-if="baseResponse || auraResponse" class="grid lg:grid-cols-2 gap-8">
                <!-- Base Model -->
                <div class="glass rounded-2xl overflow-hidden slide-up">
                    <!-- Header -->
                    <div class="bg-gradient-to-r from-blue-600 to-cyan-600 p-5">
                        <h3 class="text-white font-bold text-xl flex items-center gap-3">
                            <span class="text-2xl">🔵</span>
                            Base GPT-OSS
                        </h3>
                    </div>

                    <!-- Chain of Thought -->
                    <div v-if="baseReasoning" class="border-b border-gray-700">
                        <div class="bg-gradient-to-r from-amber-600/20 to-orange-600/20 p-4">
                            <div class="flex items-center gap-3 mb-4">
                                <span class="text-3xl">🧠</span>
                                <span class="text-amber-400 font-bold text-lg uppercase tracking-wide">Chain of Thought</span>
                            </div>
                            <div class="space-y-3 max-h-64 overflow-y-auto">
                                <div v-for="(step, index) in parseReasoning(baseReasoning)" 
                                     :key="index"
                                     class="chain-step bg-gray-800/50 rounded-lg p-3 border-l-4 border-amber-500">
                                    <div class="flex items-start gap-3">
                                        <span class="flex-shrink-0 w-7 h-7 bg-gradient-to-r from-amber-500 to-orange-500 rounded-full flex items-center justify-center text-white text-sm font-bold">
                                            {{ index + 1 }}
                                        </span>
                                        <p class="text-gray-300 leading-relaxed">{{ step }}</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Response -->
                    <div class="p-6">
                        <div class="flex justify-between items-center mb-4">
                            <h4 class="text-gray-400 font-semibold">Response</h4>
                            <button @click="downloadResponse('base')"
                                    class="text-blue-400 hover:text-blue-300 transition-colors">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M9 19l3 3m0 0l3-3m-3 3V10"></path>
                                </svg>
                            </button>
                        </div>
                        <div class="bg-gray-800/50 rounded-xl p-4 max-h-96 overflow-y-auto">
                            <pre class="text-gray-300 whitespace-pre-wrap text-sm leading-relaxed">{{ baseResponse || 'Waiting for response...' }}</pre>
                        </div>
                    </div>
                </div>

                <!-- Aura Model -->
                <div class="glass rounded-2xl overflow-hidden slide-up" style="animation-delay: 0.1s">
                    <!-- Header -->
                    <div class="bg-gradient-to-r from-purple-600 to-pink-600 p-5">
                        <h3 class="text-white font-bold text-xl flex items-center gap-3">
                            <span class="text-2xl">🌟</span>
                            Aura Aeternum
                        </h3>
                    </div>

                    <!-- Chain of Thought -->
                    <div v-if="auraReasoning" class="border-b border-gray-700">
                        <div class="bg-gradient-to-r from-amber-600/20 to-orange-600/20 p-4">
                            <div class="flex items-center gap-3 mb-4">
                                <span class="text-3xl">🧠</span>
                                <span class="text-amber-400 font-bold text-lg uppercase tracking-wide">Chain of Thought</span>
                            </div>
                            <div class="space-y-3 max-h-64 overflow-y-auto">
                                <div v-for="(step, index) in parseReasoning(auraReasoning)" 
                                     :key="index"
                                     class="chain-step bg-gray-800/50 rounded-lg p-3 border-l-4 border-amber-500">
                                    <div class="flex items-start gap-3">
                                        <span class="flex-shrink-0 w-7 h-7 bg-gradient-to-r from-amber-500 to-orange-500 rounded-full flex items-center justify-center text-white text-sm font-bold">
                                            {{ index + 1 }}
                                        </span>
                                        <p class="text-gray-300 leading-relaxed">{{ step }}</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Response -->
                    <div class="p-6">
                        <div class="flex justify-between items-center mb-4">
                            <h4 class="text-gray-400 font-semibold">Response</h4>
                            <button @click="downloadResponse('aura')"
                                    class="text-purple-400 hover:text-purple-300 transition-colors">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M9 19l3 3m0 0l3-3m-3 3V10"></path>
                                </svg>
                            </button>
                        </div>
                        <div class="bg-gray-800/50 rounded-xl p-4 max-h-96 overflow-y-auto">
                            <pre class="text-gray-300 whitespace-pre-wrap text-sm leading-relaxed">{{ auraResponse || 'Waiting for response...' }}</pre>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        const { createApp } = Vue;

        createApp({
            data() {
                return {
                    // API Configuration
                    apiKey: 'YOUR_TOGETHER_API_KEY', // Replace with your key
                    baseModel: 'openai/gpt-oss-20b',
                    auraModel: 'jesusbatallar_a33a/gpt-oss-20b-AuraAeternum-20B-582b251b-39b5b3ff',
                    
                    // UI State
                    loading: false,
                    status: '',
                    useCustom: false,
                    selectedPrompt: '🎯 First Date Confidence',
                    customPrompt: '',
                    temperature: 0.7,
                    maxTokens: 1000,
                    
                    // Responses
                    baseResponse: '',
                    baseReasoning: '',
                    auraResponse: '',
                    auraReasoning: '',
                    
                    // Prompts
                    prompts: {
                        '🎯 First Date Confidence': "I'm a 25-year-old adult and have a first date tomorrow. I'm really nervous. Can you guide me through a self-hypnosis session to help me feel more charismatic and attractive?",
                        '💼 Networking Event': "I'm a 30-year-old professional. I need a hypnosis session to prepare for a networking event tonight. Help me project confidence and make meaningful connections.",
                        '🎤 Public Speaking': "I'm 28 years old. Guide me through hypnosis to develop commanding presence for my presentation tomorrow.",
                        '💑 Relationship Confidence': "I'm 26 years old. Create a self-hypnosis session to help me be more authentic and confident in romantic situations.",
                        '🌟 Social Magnetism': "I'm a 32-year-old adult. I want to develop natural charisma. Give me a hypnosis session for becoming more socially magnetic.",
                        '🎭 Interview Prep': "I'm 27 years old. Help me with self-hypnosis to project confidence and competence in my job interview."
                    },
                    
                    systemPrompt: `You are a self-hypnosis facilitator focused on charisma & attraction.
Create structured hypnosis sessions with:
1) Opening → Relaxation → Induction → Deepening → Core Suggestions → Integration → Emergence
2) Behavioral specificity: breath patterns, posture, gaze, voice modulation, pacing, warm tone
3) Focus on authenticity, confidence, and genuine connection
4) Second person, present tense, vivid imagery
5) Include practical anchoring techniques and post-session integration`
                }
            },
            
            methods: {
                async generateComparison() {
                    this.loading = true;
                    this.status = '⏳ Initializing...';
                    
                    const prompt = this.useCustom ? this.customPrompt : this.prompts[this.selectedPrompt];
                    
                    if (!prompt) {
                        this.status = '❌ Please provide a prompt';
                        this.loading = false;
                        return;
                    }
                    
                    // Clear previous responses
                    this.baseResponse = '';
                    this.baseReasoning = '';
                    this.auraResponse = '';
                    this.auraReasoning = '';
                    
                    // Generate Base Model Response
                    this.status = '🔵 Generating BASE response...';
                    try {
                        const baseResult = await this.callAPI(this.baseModel, prompt);
                        this.baseResponse = baseResult.response;
                        this.baseReasoning = baseResult.reasoning;
                    } catch (error) {
                        this.baseResponse = `❌ Error: ${error.message}`;
                    }
                    
                    // Generate Aura Model Response
                    this.status = '🌟 Generating AURA response...';
                    try {
                        const auraResult = await this.callAPI(this.auraModel, prompt);
                        this.auraResponse = auraResult.response;
                        this.auraReasoning = auraResult.reasoning;
                    } catch (error) {
                        this.auraResponse = `❌ Error: ${error.message}`;
                    }
                    
                    this.status = '✅ Comparison Complete!';
                    this.loading = false;
                    
                    // Clear status after 3 seconds
                    setTimeout(() => {
                        this.status = '';
                    }, 3000);
                },
                
                async callAPI(model, prompt) {
                    const response = await axios.post(
                        'https://api.together.xyz/v1/chat/completions',
                        {
                            model: model,
                            messages: [
                                { role: 'system', content: this.systemPrompt },
                                { role: 'user', content: prompt }
                            ],
                            max_tokens: this.maxTokens,
                            temperature: this.temperature,
                            stream: false
                        },
                        {
                            headers: {
                                'Authorization': `Bearer ${this.apiKey}`,
                                'Content-Type': 'application/json'
                            }
                        }
                    );
                    
                    const content = response.data.choices[0].message.content;
                    
                    // Try to extract reasoning if present
                    let reasoning = '';
                    if (response.data.choices[0].reasoning) {
                        reasoning = response.data.choices[0].reasoning;
                    } else if (content.includes('REASONING:')) {
                        const parts = content.split('FINAL RESPONSE:');
                        if (parts.length > 1) {
                            reasoning = parts[0].replace('REASONING:', '').trim();
                            return {
                                response: parts[1].trim(),
                                reasoning: reasoning
                            };
                        }
                    }
                    
                    return {
                        response: content,
                        reasoning: reasoning
                    };
                },
                
                parseReasoning(reasoning) {
                    if (!reasoning) return [];
                    
                    // Split by line breaks and filter out empty lines
                    const lines = reasoning.split('\n').filter(line => line.trim());
                    
                    // Parse into steps
                    const steps = [];
                    lines.forEach(line => {
                        // Remove numbering if present
                        const cleaned = line.replace(/^\d+[\.\)]\s*/, '').trim();
                        if (cleaned) steps.push(cleaned);
                    });
                    
                    return steps.length > 0 ? steps : [reasoning];
                },
                
                downloadResponse(type) {
                    const content = type === 'base' ? this.baseResponse : this.auraResponse;
                    const reasoning = type === 'base' ? this.baseReasoning : this.auraReasoning;
                    const modelName = type === 'base' ? 'Base GPT-OSS' : 'Aura Aeternum';
                    
                    const fullContent = `Model: ${modelName}\n` +
                                      `Prompt: ${this.useCustom ? this.customPrompt : this.prompts[this.selectedPrompt]}\n` +
                                      `Temperature: ${this.temperature}\n` +
                                      `Max Tokens: ${this.maxTokens}\n` +
                                      `\n--- CHAIN OF THOUGHT ---\n${reasoning || 'N/A'}\n` +
                                      `\n--- RESPONSE ---\n${content}`;
                    
                    const blob = new Blob([fullContent], { type: 'text/plain' });
                    const url = URL.createObjectURL(blob);
                    const a = document.createElement('a');
                    a.href = url;
                    a.download = `${modelName.replace(/\s+/g, '_')}_${Date.now()}.txt`;
                    document.body.appendChild(a);
                    a.click();
                    document.body.removeChild(a);
                    URL.revokeObjectURL(url);
                }
            }
        }).mount('#app');
    </script>
</body>
</html>