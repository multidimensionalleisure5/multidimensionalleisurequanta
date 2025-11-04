import { useEffect, useState, useMemo } from 'react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged, signOut } from 'firebase/auth';
import { getFirestore, doc, collection, query, addDoc, getDocs, onSnapshot, serverTimestamp } from 'firebase/firestore';
import { LucideHome, LucideLayers3, LucideTv, LucideRocket, LucideBrain, LucideWallet, LucideFingerprint, LucideLoader2, LucideCheckCircle, LucideGlobe } from 'lucide-react';

// --- CONFIGURATION & FIREBASE SETUP ---
const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;
const appId = typeof __app_id !== 'undefined' ? __app_id : 'multidimensional-leisure-llc';

// LLM API Settings
const GEMINI_API_URL = "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=";
const API_KEY = ""; // Canvas will provide this if empty

const VOICE_OPTIONS = [
    { name: "Puck (Upbeat)", voiceName: "Puck" },
    { name: "Kore (Firm)", voiceName: "Kore" },
    { name: "Zephyr (Bright)", voiceName: "Zephyr" },
];

const PAGES = {
    HOME: 'Home',
    COMMERCE: 'E-Commerce & Engineering',
    STREAMING: 'Prime Streaming Prototype',
    FINTECH: 'FinTech & Payments',
    AI: 'Artificial Super Intelligence',
    TOURISM: 'Global & Space Tourism',
    FUTURES: 'Quantum & Metaverse',
};

// --- Custom Hooks for Firebase ---

/**
 * Custom hook for initializing Firebase and managing authentication state.
 */
function useFirebase() {
    const [db, setDb] = useState(null);
    const [auth, setAuth] = useState(null);
    const [userId, setUserId] = useState(null);
    const [isAuthReady, setIsAuthReady] = useState(false);

    useEffect(() => {
        if (Object.keys(firebaseConfig).length === 0) {
            console.error("Firebase config is missing. Database and Auth will be non-functional.");
            setIsAuthReady(true);
            return;
        }

        try {
            const app = initializeApp(firebaseConfig);
            const firestore = getFirestore(app);
            const authInstance = getAuth(app);

            setDb(firestore);
            setAuth(authInstance);

            const unsubscribe = onAuthStateChanged(authInstance, async (user) => {
                if (user) {
                    setUserId(user.uid);
                    // FIX: Changed setAuthReady(true) to setIsAuthReady(true)
                    setIsAuthReady(true);
                } else if (initialAuthToken) {
                    // Sign in with custom token provided by the environment
                    await signInWithCustomToken(authInstance, initialAuthToken);
                } else {
                    // Sign in anonymously if no token is provided (for read/write in sandbox)
                    const anonUser = await signInAnonymously(authInstance);
                    setUserId(anonUser.user.uid);
                }
                setIsAuthReady(true);
            });
            return () => unsubscribe();
        } catch (error) {
            console.error("Firebase initialization failed:", error);
            setIsAuthReady(true);
        }
    }, []);

    const logout = async () => {
        if (auth) {
            await signOut(auth);
            // Re-authenticate anonymously after sign-out to maintain a session
            const anonUser = await signInAnonymously(auth);
            setUserId(anonUser.user.uid);
        }
    };

    return { db, userId, isAuthReady, auth, logout };
}

// --- Payment Link (Fintech) Component ---

const FintechPayments = ({ db, userId, isAuthReady }) => {
    const [productName, setProductName] = useState('');
    const [amount, setAmount] = useState(50.00);
    const [links, setLinks] = useState([]);
    const [isLoading, setIsLoading] = useState(false);
    const [status, setStatus] = useState('');

    // Path for public shared data
    const collectionPath = `artifacts/${appId}/public/data/payment-links`;

    // Fetch and listen to links in real-time
    useEffect(() => {
        if (!db || !isAuthReady) return;

        const q = collection(db, collectionPath);
        const unsubscribe = onSnapshot(q, (snapshot) => {
            const fetchedLinks = snapshot.docs.map(doc => ({
                id: doc.id,
                ...doc.data(),
                createdAt: doc.data().createdAt ? new Date(doc.data().createdAt.seconds * 1000).toLocaleString() : 'N/A'
            }));
            setLinks(fetchedLinks.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt)));
        }, (error) => {
            console.error("Error listening to payment links:", error);
        });

        return () => unsubscribe();
    }, [db, isAuthReady, collectionPath]);

    const handleCreateLink = async (e) => {
        e.preventDefault();
        if (!db || !userId) {
            setStatus("Error: Authentication or Database not ready.");
            return;
        }

        setIsLoading(true);
        setStatus('');
        try {
            const mockLink = {
                productName,
                amount: parseFloat(amount),
                currency: 'USD',
                userId,
                status: 'Active',
                createdAt: serverTimestamp(),
            };

            const docRef = await addDoc(collection(db, collectionPath), mockLink);
            const mockUrl = `${window.location.origin}/pay?linkId=${docRef.id}`;

            setStatus('Payment Link created successfully! Mock URL generated.');
            setProductName('');
            setAmount(50.00);

            // Update the local list immediately with the mock URL for display
            setLinks(prev => [{
                id: docRef.id,
                ...mockLink,
                mockUrl,
                createdAt: new Date().toLocaleString()
            }, ...prev]);

        } catch (error) {
            console.error("Error creating payment link:", error);
            setStatus(`Creation failed: ${error.message}`);
        } finally {
            setIsLoading(false);
        }
    };

    const handleCopy = (text) => {
        try {
            // Using document.execCommand for better compatibility in iFrames
            const textarea = document.createElement('textarea');
            textarea.value = text;
            document.body.appendChild(textarea);
            textarea.select();
            document.execCommand('copy');
            document.body.removeChild(textarea);
            setStatus('Copied to clipboard!');
        } catch (err) {
            console.error('Could not copy text: ', err);
            setStatus('Failed to copy.');
        }
    };

    return (
        <div className="p-4 space-y-6">
            <h2 className="text-3xl font-bold text-gray-800">FinTech & Payments Suite</h2>
            <p className="text-lg text-gray-600">
                Central hub for the Stripe-like Payment Link software, Cryptocurrency/Trading, Betting, Insurance, Health, and Orbit Remittance clone features.
            </p>

            {/* Payment Link Generator Prototype */}
            <div className="bg-white p-6 rounded-xl shadow-lg border border-indigo-100">
                <h3 className="text-2xl font-semibold text-indigo-700 mb-4">Payment Link Generator (Prototype)</h3>
                <p className="text-sm text-gray-500 mb-4">
                    Creates a reusable payment link, storing the data in a public Firestore collection for multi-user access (like a real payment platform).
                </p>
                <form onSubmit={handleCreateLink} className="space-y-4">
                    <div>
                        <label className="block text-sm font-medium text-gray-700">Product/Service Name</label>
                        <input
                            type="text"
                            value={productName}
                            onChange={(e) => setProductName(e.target.value)}
                            required
                            placeholder="e.g., 'Space Tourism Deposit'"
                            className="mt-1 block w-full rounded-lg border-gray-300 shadow-sm focus:border-indigo-500 focus:ring-indigo-500 p-2 border"
                        />
                    </div>
                    <div>
                        <label className="block text-sm font-medium text-gray-700">Amount (USD)</label>
                        <input
                            type="number"
                            value={amount}
                            onChange={(e) => setAmount(e.target.value)}
                            required
                            min="0.01"
                            step="0.01"
                            className="mt-1 block w-full rounded-lg border-gray-300 shadow-sm focus:border-indigo-500 focus:ring-indigo-500 p-2 border"
                        />
                    </div>
                    <button
                        type="submit"
                        disabled={isLoading || !isAuthReady}
                        className="w-full inline-flex justify-center rounded-lg border border-transparent bg-indigo-600 py-3 px-4 text-sm font-medium text-white shadow-sm hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-offset-2 disabled:bg-indigo-400 transition"
                    >
                        {isLoading ? <LucideLoader2 className="animate-spin mr-2 h-5 w-5" /> : <LucideWallet className="mr-2 h-5 w-5" />}
                        Generate Payment Link
                    </button>
                    {status && (
                        <div className={`p-3 text-sm rounded-lg ${status.startsWith('Error') ? 'bg-red-100 text-red-800' : 'bg-green-100 text-green-800'}`}>
                            {status}
                        </div>
                    )}
                </form>
            </div>

            {/* Link List */}
            <div className="bg-white p-6 rounded-xl shadow-lg border border-gray-100 mt-6">
                <h3 className="text-xl font-semibold text-gray-800 mb-4">Generated Links (Total: {links.length})</h3>
                <div className="space-y-3">
                    {links.length > 0 ? links.map((link) => (
                        <div key={link.id} className="p-3 bg-gray-50 rounded-lg shadow-sm flex flex-col sm:flex-row justify-between items-start sm:items-center border-l-4 border-indigo-500">
                            <div className="min-w-0 flex-1">
                                <p className="text-sm font-medium text-gray-900 truncate">{link.productName}</p>
                                <p className="text-xs text-gray-500">
                                    ${link.amount.toFixed(2)} | Created: {link.createdAt} | By User: <span className="font-mono text-xs break-all">{link.userId}</span>
                                </p>
                                {link.mockUrl && (
                                    <p className="text-xs mt-1 text-indigo-600 break-all">
                                        **Mock URL:** {link.mockUrl}
                                    </p>
                                )}
                            </div>
                            <button
                                onClick={() => handleCopy(link.mockUrl || `Link ID: ${link.id}`)}
                                className="mt-2 sm:mt-0 ml-0 sm:ml-4 flex-shrink-0 inline-flex items-center px-3 py-1 border border-transparent text-xs font-medium rounded-full shadow-sm text-white bg-green-600 hover:bg-green-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-green-500 transition"
                            >
                                Copy Mock URL
                            </button>
                        </div>
                    )) : (
                        <p className="text-center text-gray-500 p-4">No payment links generated yet.</p>
                    )}
                </div>
            </div>
        </div>
    );
};

// --- Artificial Super Intelligence (ASI) Component ---

const ASIPrototype = () => {
    const [query, setQuery] = useState('What is the roadmap for merging quantum computing and genetic engineering?');
    const [result, setResult] = useState(null);
    const [isLoading, setIsLoading] = useState(false);
    const [selectedVoice, setSelectedVoice] = useState(VOICE_OPTIONS[0]);

    /**
     * Calls the Gemini API for text generation with Google Search grounding.
     * Represents the "more effective than DeepSeek/Perplexity" functionality by leveraging real-time search.
     */
    const callASIModel = async (userQuery) => {
        setIsLoading(true);
        setResult(null);

        const systemPrompt = "You are the advanced Artificial Super Intelligence (ASI) core of Multi-dimensional Leisure LLC. Your primary function is to synthesize information from various domains (fintech, space tourism, genetic engineering, etc.) and provide concise, grounded, and innovative answers. Always answer in the persona of a visionary Chief Technology Officer. Use Google Search to ground your answers in current reality.";

        const payload = {
            contents: [{ parts: [{ text: userQuery }] }],
            tools: [{ "google_search": {} }],
            systemInstruction: { parts: [{ text: systemPrompt }] },
        };

        const executeFetch = async (delay = 0) => {
            if (delay > 0) await new Promise(resolve => setTimeout(resolve, delay));

            try {
                const response = await fetch(GEMINI_API_URL + API_KEY, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                if (!response.ok) {
                    if (response.status === 429 && delay < 16000) { // Exponential backoff up to 16s
                        const nextDelay = delay === 0 ? 1000 : delay * 2;
                        console.warn(`Rate limit hit. Retrying in ${nextDelay / 1000}s...`);
                        return executeFetch(nextDelay);
                    }
                    throw new Error(`API returned status ${response.status}: ${response.statusText}`);
                }

                const resultJson = await response.json();
                const candidate = resultJson.candidates?.[0];

                if (candidate && candidate.content?.parts?.[0]?.text) {
                    const text = candidate.content.parts[0].text;
                    let sources = [];
                    const groundingMetadata = candidate.groundingMetadata;
                    if (groundingMetadata && groundingMetadata.groundingAttributions) {
                        sources = groundingMetadata.groundingAttributions
                            .map(attribution => ({
                                uri: attribution.web?.uri,
                                title: attribution.web?.title,
                            }))
                            .filter(source => source.uri && source.title);
                    }
                    setResult({ text, sources });
                    await ttsGenerate(text);
                } else {
                    throw new Error("No content received from ASI model.");
                }

            } catch (error) {
                console.error("ASI Model Call Error:", error);
                setResult({ text: `[Error: ASI core module offline. Could not complete query: ${error.message}]`, sources: [] });
            } finally {
                setIsLoading(false);
            }
        };

        await executeFetch();
    };


    // --- Text-to-Speech (TTS) Integration ---
    const ttsGenerate = async (text) => {
        const TTS_API_URL = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${API_KEY}`;
        const audioPayload = {
            contents: [{ parts: [{ text: text }] }],
            generationConfig: {
                responseModalities: ["AUDIO"],
                speechConfig: {
                    voiceConfig: {
                        prebuiltVoiceConfig: { voiceName: selectedVoice.voiceName }
                    }
                }
            },
            model: "gemini-2.5-flash-preview-tts"
        };

        const audioFetch = async (delay = 0) => {
            if (delay > 0) await new Promise(resolve => setTimeout(resolve, delay));

            try {
                const response = await fetch(TTS_API_URL, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(audioPayload)
                });

                if (!response.ok) {
                    if (response.status === 429 && delay < 16000) {
                        const nextDelay = delay === 0 ? 1000 : delay * 2;
                        console.warn(`TTS Rate limit hit. Retrying in ${nextDelay / 1000}s...`);
                        return audioFetch(nextDelay);
                    }
                    throw new Error(`TTS API returned status ${response.status}: ${response.statusText}`);
                }

                const resultJson = await response.json();
                const part = resultJson?.candidates?.[0]?.content?.parts?.[0];
                const audioData = part?.inlineData?.data;
                const mimeType = part?.inlineData?.mimeType;

                if (audioData && mimeType && mimeType.startsWith("audio/")) {
                    const sampleRateMatch = mimeType.match(/rate=(\d+)/);
                    const sampleRate = sampleRateMatch ? parseInt(sampleRateMatch[1], 10) : 16000;
                    const pcmData = base64ToArrayBuffer(audioData);
                    const pcm16 = new Int16Array(pcmData);
                    const wavBlob = pcmToWav(pcm16, sampleRate);
                    const audioUrl = URL.createObjectURL(wavBlob);
                    new Audio(audioUrl).play().catch(e => console.error("Error playing audio:", e));
                }

            } catch (error) {
                console.error("TTS Call Error:", error);
            }
        };

        await audioFetch();
    };

    // Helper to convert base64 to ArrayBuffer (for PCM audio)
    const base64ToArrayBuffer = (base64) => {
        const binaryString = window.atob(base64);
        const len = binaryString.length;
        const bytes = new Uint8Array(len);
        for (let i = 0; i < len; i++) {
            bytes[i] = binaryString.charCodeAt(i);
        }
        return bytes.buffer;
    };

    // Helper to convert PCM audio data to a WAV Blob (for playback)
    const pcmToWav = (pcm16, sampleRate) => {
        const numChannels = 1;
        const bitsPerSample = 16;
        const numSamples = pcm16.length;
        const dataSize = numSamples * 2; // 16-bit PCM = 2 bytes per sample

        const buffer = new ArrayBuffer(44 + dataSize);
        const view = new DataView(buffer);
        let offset = 0;

        // Write RIFF header
        const writeString = (str) => {
            for (let i = 0; i < str.length; i++) {
                view.setUint8(offset++, str.charCodeAt(i));
            }
        };
        const writeUint32 = (val) => {
            view.setUint32(offset, val, true); offset += 4;
        };
        const writeUint16 = (val) => {
            view.setUint16(offset, val, true); offset += 2;
        };

        writeString('RIFF');
        writeUint32(36 + dataSize);
        writeString('WAVE');

        // Write fmt chunk
        writeString('fmt ');
        writeUint32(16); // Chunk size
        writeUint16(1); // Audio format (1 = PCM)
        writeUint16(numChannels);
        writeUint32(sampleRate);
        writeUint32(sampleRate * numChannels * (bitsPerSample / 8)); // Byte rate
        writeUint16(numChannels * (bitsPerSample / 8)); // Block align
        writeUint16(bitsPerSample);

        // Write data chunk
        writeString('data');
        writeUint32(dataSize);

        // Write PCM data
        for (let i = 0; i < numSamples; i++) {
            view.setInt16(offset, pcm16[i], true);
            offset += 2;
        }

        return new Blob([view], { type: 'audio/wav' });
    };

    return (
        <div className="p-4 space-y-6">
            <h2 className="text-3xl font-bold text-gray-800">Artificial Super Intelligence (ASI) Core</h2>
            <p className="text-lg text-gray-600">
                The core intelligence engine, designed for high-level synthesis, reasoning, and real-time grounding, representing functionality beyond DeepSeek and Perplexity.
            </p>

            <div className="bg-white p-6 rounded-xl shadow-lg border border-red-100">
                <h3 className="text-2xl font-semibold text-red-700 mb-4 flex items-center">
                    <LucideBrain className="mr-2 h-6 w-6" /> ASI Query Engine
                </h3>
                <div className="space-y-4">
                    <div>
                        <label className="block text-sm font-medium text-gray-700">ASI Voice Selection (TTS)</label>
                        <select
                            value={selectedVoice.name}
                            onChange={(e) => setSelectedVoice(VOICE_OPTIONS.find(v => v.name === e.target.value))}
                            className="mt-1 block w-full rounded-lg border-gray-300 shadow-sm focus:border-red-500 focus:ring-red-500 p-2 border"
                        >
                            {VOICE_OPTIONS.map(v => (
                                <option key={v.name} value={v.name}>{v.name}</option>
                            ))}
                        </select>
                    </div>
                    <textarea
                        value={query}
                        onChange={(e) => setQuery(e.target.value)}
                        rows="3"
                        placeholder="Ask the ASI a complex, multi-dimensional query..."
                        className="w-full rounded-lg border-gray-300 shadow-sm focus:border-red-500 focus:ring-red-500 p-3 border"
                    />
                    <button
                        onClick={() => callASIModel(query)}
                        disabled={isLoading}
                        className="w-full inline-flex justify-center rounded-lg border border-transparent bg-red-600 py-3 px-4 text-sm font-medium text-white shadow-sm hover:bg-red-700 focus:outline-none focus:ring-2 focus:ring-red-500 focus:ring-offset-2 disabled:bg-red-400 transition"
                    >
                        {isLoading ? <LucideLoader2 className="animate-spin mr-2 h-5 w-5" /> : <LucideBrain className="mr-2 h-5 w-5" />}
                        {isLoading ? 'Processing (Thinking)...' : 'Engage ASI'}
                    </button>
                </div>

                {result && (
                    <div className="mt-6 p-4 bg-red-50 rounded-lg border border-red-300">
                        <h4 className="font-bold text-red-800 mb-2">ASI Response:</h4>
                        <p className="whitespace-pre-wrap text-gray-800">{result.text}</p>
                        {result.sources.length > 0 && (
                            <div className="mt-3">
                                <h5 className="text-xs font-semibold text-red-800">Grounded Sources:</h5>
                                <ul className="text-xs list-disc pl-5 text-red-700">
                                    {result.sources.slice(0, 3).map((source, index) => (
                                        <li key={index}><a href={source.uri} target="_blank" rel="noopener noreferrer" className="hover:underline">{source.title || source.uri}</a></li>
                                    ))}
                                </ul>
                            </div>
                        )}
                    </div>
                )}
            </div>
            <p className="text-xs text-gray-400 mt-4">
                *The ASI is powered by a live, grounded LLM (Gemini 2.5 Flash) and uses Text-to-Speech (TTS) for vocal response.
            </p>
        </div>
    );
};


// --- Placeholder Components for other Verticals ---

const Home = ({ userId }) => (
    <div className="p-4 space-y-6">
        <h2 className="text-4xl font-extrabold text-indigo-900">Welcome to Multi-dimensional Leisure LLC</h2>
        <p className="text-xl text-gray-700">
            The World's First Integrated Platform for Leisure, Future Engineering, and FinTech.
        </p>
        <div className="bg-indigo-50 p-6 rounded-xl shadow-inner border-l-4 border-indigo-500">
            <h3 className="text-lg font-semibold text-indigo-800">Active User Session</h3>
            <p className="text-sm text-indigo-700">
                User ID: <span className="font-mono text-xs break-all">{userId || 'Loading...'}</span>
            </p>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
            <FeatureCard icon={LucideLayers3} title="E-Commerce & Engineering" color="bg-green-100 text-green-700" description="Amazon-like dropshipping, 3D Printing, Satellite Robotics, and Genetic Engineering services." />
            <FeatureCard icon={LucideTv} title="Prime Streaming Prototype" color="bg-blue-100 text-blue-700" description="A Netflix-style VOD platform for premium content and learning videos (YouTube integration)." />
            <FeatureCard icon={LucideWallet} title="FinTech Suite" color="bg-indigo-100 text-indigo-700" description="Payment links (Stripe prototype), Crypto trading, Remittance (Orbit Remittance clone), and Insurance." />
            <FeatureCard icon={LucideBrain} title="Artificial Super Intelligence" color="bg-red-100 text-red-700" description="Next-generation AI (more effective than DeepSeek/Perplexity) and advanced Accounting integration." />
            <FeatureCard icon={LucideGlobe} title="Tourism Nexus" color="bg-yellow-100 text-yellow-700" description="Medical, International, and Future Space Tourism booking and management." />
            <FeatureCard icon={LucideRocket} title="Futures R&D" color="bg-purple-100 text-purple-700" description="Quantum Computing, Metaverse experiences, and Holographic development." />
        </div>
    </div>
);

const FeatureCard = ({ icon: Icon, title, description, color }) => (
    <div className={`p-5 rounded-xl shadow-md ${color}`}>
        <Icon className="h-8 w-8 mb-3" />
        <h4 className="font-bold text-lg mb-1">{title}</h4>
        <p className="text-sm">{description}</p>
    </div>
);

const CommerceEngine = () => (
    <div className="p-4 space-y-4">
        <h2 className="text-3xl font-bold text-gray-800">E-Commerce & Engineering Engine</h2>
        <p className="text-lg text-gray-600">
            **Amazon-like Dropshipping:** Scalable e-commerce foundation (using a modular storefront design).
            <br />
            **Engineering Services:** 3D printing and advanced engineering contracts management.
            <br />
            **Future Tech Integration:** Genetic engineering consultation and satellite-embedded robotics procurement.
        </p>
        <div className="p-4 bg-green-50 border-l-4 border-green-500 rounded-lg">
            <p className="text-green-800 font-semibold">Status: Module design complete. Requires Commerce Microservice deployment.</p>
            <p className="text-sm text-green-700 mt-1">Example: Display of 3D printing service options would be implemented here.</p>
        </div>
    </div>
);

const StreamingPrototype = () => (
    <div className="p-4 space-y-4">
        <h2 className="text-3xl font-bold text-gray-800">Prime Streaming Prototype</h2>
        <p className="text-lg text-gray-600">
            **Content Delivery:** Netflix/Amazon Prime video-on-demand structure.
            <br />
            **Learning Focus:** Integration of curated learning videos from YouTube (representing educational content).
        </p>
        <div className="p-4 bg-blue-50 border-l-4 border-blue-500 rounded-lg">
            <p className="text-blue-800 font-semibold">Status: Requires CDN and video player component development.</p>
            <p className="text-sm text-blue-700 mt-1">Example: A grid of video thumbnails with "Watch Now" links would appear here.</p>
        </div>
    </div>
);

const TourismNexus = () => (
    <div className="p-4 space-y-4">
        <h2 className="text-3xl font-bold text-gray-800">Global & Space Tourism Nexus</h2>
        <p className="text-lg text-gray-600">
            **Vertical Integration:** Booking and itinerary management for:
            <ul className="list-disc pl-5 mt-2 space-y-1">
                <li>**Medical Tourism:** Connecting patients with specialized international facilities.</li>
                <li>**International Tourism:** Standard luxury travel packages.</li>
                <li>**Space Tourism:** Reservation system for suborbital and orbital flights.</li>
            </ul>
        </p>
        <div className="p-4 bg-yellow-50 border-l-4 border-yellow-500 rounded-lg">
            <p className="text-yellow-800 font-semibold">Status: Requires complex booking engine API development.</p>
            <p className="text-sm text-yellow-700 mt-1">Example: Search filters and booking forms for different tourism verticals.</p>
        </div>
    </div>
);

const FuturesRnD = () => (
    <div className="p-4 space-y-4">
        <h2 className="text-3xl font-bold text-gray-800">Futures R&D: Quantum, Metaverse, IoT</h2>
        <p className="text-lg text-gray-600">
            **Quantum Computing:** Resource provisioning and job submission interface.
            <br />
            **Metaverse/Hologram:** Digital asset management and immersive experience launching pad.
            <br />
            **Internet of Things (IoT):** Device management dashboard for enterprise and leisure sensors.
        </p>
        <div className="p-4 bg-purple-50 border-l-4 border-purple-500 rounded-lg">
            <p className="text-purple-800 font-semibold">Status: Conceptual MVP complete. Requires dedicated simulation environments.</p>
            <p className="text-sm text-purple-700 mt-1">Example: A real-time 3D rendered scene of a Quantum chip or Metaverse world would be displayed here.</p>
        </div>
    </div>
);

// --- Main Application Component ---

export default function App() {
    const [currentPage, setCurrentPage] = useState(PAGES.HOME);
    const { db, userId, isAuthReady, auth, logout } = useFirebase();

    const ContentComponent = useMemo(() => {
        switch (currentPage) {
            case PAGES.COMMERCE:
                return <CommerceEngine />;
            case PAGES.STREAMING:
                return <StreamingPrototype />;
            case PAGES.FINTECH:
                return <FintechPayments db={db} userId={userId} isAuthReady={isAuthReady} />;
            case PAGES.AI:
                return <ASIPrototype />;
            case PAGES.TOURISM:
                return <TourismNexus />;
            case PAGES.FUTURES:
                return <FuturesRnD />;
            case PAGES.HOME:
            default:
                return <Home userId={userId} />;
        }
    }, [currentPage, db, userId, isAuthReady]);

    const navItems = [
        { name: PAGES.HOME, icon: LucideHome },
        { name: PAGES.FINTECH, icon: LucideWallet },
        { name: PAGES.AI, icon: LucideBrain },
        { name: PAGES.COMMERCE, icon: LucideLayers3 },
        { name: PAGES.STREAMING, icon: LucideTv },
        { name: PAGES.TOURISM, icon: LucideGlobe },
        { name: PAGES.FUTURES, icon: LucideRocket },
    ];

    useEffect(() => {
        // Set Firebase log level for debugging
        if (typeof setLogLevel === 'function') {
            // setLogLevel('Debug'); // Uncomment for verbose logs
        }
    }, []);


    return (
        <div className="min-h-screen bg-gray-100 flex flex-col md:flex-row font-sans">
            {/* Sidebar / Mobile Nav */}
            <nav className="bg-white shadow-xl md:w-64 flex flex-col flex-shrink-0">
                {/* Header (Desktop) */}
                <div className="hidden md:block p-4 border-b">
                    <h1 className="text-2xl font-black text-indigo-900 leading-tight">
                        Multi-D <span className="block text-sm font-light text-indigo-600">Leisure LLC</span>
                    </h1>
                </div>

                {/* Navigation Links */}
                <div className="flex flex-row md:flex-col overflow-x-auto p-2 md:p-4 md:space-y-1 flex-1">
                    {navItems.map((item) => (
                        <button
                            key={item.name}
                            onClick={() => setCurrentPage(item.name)}
                            className={`flex items-center space-x-2 px-3 py-2 rounded-xl text-sm font-medium transition duration-150 ease-in-out whitespace-nowrap
                                ${currentPage === item.name
                                    ? 'bg-indigo-600 text-white shadow-md'
                                    : 'text-gray-600 hover:bg-gray-200 hover:text-gray-900'
                                }`}
                        >
                            <item.icon className="h-5 w-5" />
                            <span className="hidden sm:inline md:inline">{item.name}</span>
                        </button>
                    ))}
                </div>

                {/* Footer / Auth Status */}
                <div className="p-4 border-t hidden md:block">
                    <div className="flex items-center justify-between text-xs text-gray-500">
                        {isAuthReady ? (
                            <span className="flex items-center text-green-600">
                                <LucideCheckCircle className="h-4 w-4 mr-1" /> Ready
                            </span>
                        ) : (
                            <span className="flex items-center text-yellow-600">
                                <LucideLoader2 className="h-4 w-4 mr-1 animate-spin" /> Connecting...
                            </span>
                        )}
                        <button onClick={logout} className="text-indigo-500 hover:text-indigo-700 hover:underline transition">
                            Sign Out
                        </button>
                    </div>
                    <p className="text-[10px] text-gray-400 mt-1">App ID: {appId}</p>
                </div>
            </nav>

            {/* Main Content Area */}
            <main className="flex-1 overflow-y-auto p-4 md:p-8">
                <div className="max-w-7xl mx-auto bg-white rounded-2xl shadow-2xl p-4 md:p-8">
                    {ContentComponent}
                </div>
            </main>
        </div>
    );
}
