import React, { useState, useEffect, useRef } from ‘react’;
import { LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer } from ‘recharts’;
import { Play, Pause, RotateCcw, Settings } from ‘lucide-react’;

const MatterAntimatterSimulator = () => {
// Framework parameters (matching your specifications)
const [params, setParams] = useState({
alpha1: 0.02,   // SDKP
alpha2: 0.001,  // SD&N
alpha3: 0.0015, // QCC
alpha4: 0.0001, // EOS
alpha5: 0.005,  // VFE
lambda_m: 1.0,
lambda_am: 0.95,
gamma_m: 0.1,
gamma_am: 0.1,
mu: 0.05,
vfe_center: 500,
vfe_sigma: 20,
eos_enabled: true,
dt: 0.1,
max_time: 1000,
target_asymmetry: 6e-10
});

// Simulation state
const [isRunning, setIsRunning] = useState(false);
const [currentTime, setCurrentTime] = useState(0);
const [data, setData] = useState([]);
const [showSettings, setShowSettings] = useState(false);
const [finalMetrics, setFinalMetrics] = useState(null);
const [entropyIntegral, setEntropyIntegral] = useState(0);
const [matterDominanceOnset, setMatterDominanceOnset] = useState(null);

// Animation refs
const intervalRef = useRef(null);
const psiMRef = useRef({ real: 1e-4, imag: 0 });
const psiAmRef = useRef({ real: 1e-4, imag: 0 });

// Complex number operations
const complexMagnitude = (z) => Math.sqrt(z.real * z.real + z.imag * z.imag);
const complexMultiply = (a, b) => ({
real: a.real * b.real - a.imag * b.imag,
imag: a.real * b.imag + a.imag * b.real
});

// Framework forcing functions (matching your templates)
const calculateSDKP = (t) => {
// F_SDKP(t) = α₁ · S(t)·D(t) / (V(t)·T(t))
const S = 1 + 0.1 * Math.sin(0.05 * t);
const D = 1 + 0.05 * Math.cos(0.03 * t);
const V = 1 + 0.02 * Math.sin(0.02 * t);
const T = Math.max(0.1, t / 100);
return params.alpha1 * (S * D) / (V * T);
};

const calculateSDN = (t) => {
// Vibrational identity tags φ_SDN(t) = α₂ · Tag_i(t) · ∇²(Identity Field)
const tag7146 = Math.sin(7146 * t / 10000);
const tag8888 = Math.cos(8888 * t / 10000);
const tag999988889999 = Math.sin((999988889999 * t) % 10000 / 10000);
const identity_field_laplacian = Math.sin(t / 50) * Math.cos(t / 75);
return params.alpha2 * (tag7146 + 0.5 * tag8888 + 0.1 * tag999988889999) * identity_field_laplacian;
};

const calculateQCC = (t) => {
// F_QCC(t) = α₃ · ∇S_entropy(t) + δ_CP(t)
const entropy_gradient = Math.exp(-t / 300) * Math.sin(2 * Math.PI * t / 200);
const cp_violation_delta = 0.33e-3 * Math.sin(2 * Math.PI * t / 200);
return params.alpha3 * (entropy_gradient + cp_violation_delta);
};

const calculateEOS = (t) => {
if (!params.eos_enabled) return 0;
// τ_EOS = 1/(1 - v_orb/v_escape) ≈ 1.000037
const tau_eos = 1.000037;
const orbital_phase = 2 * Math.PI * t / 365.25; // Earth year
const time_dilation_effect = (tau_eos - 1) * Math.sin(orbital_phase);
return params.alpha4 * time_dilation_effect;
};

const calculateVFE = (t) => {
// F_VFE(t) = α₅ · exp(-((t - t₀)/σ)²)
const dt = t - params.vfe_center;
const gaussian_burst = Math.exp(-(dt * dt) / (2 * params.vfe_sigma * params.vfe_sigma));
return params.alpha5 * gaussian_burst;
};

const calculateForcing = (t, isMatter) => {
const sdkp = calculateSDKP(t);
const sdn = calculateSDN(t);
const qcc = calculateQCC(t);
const eos = calculateEOS(t);
const vfe = calculateVFE(t);

```
// Asymmetry from QCC consciousness collapse bias
// Matter gets slight positive bias, antimatter gets negative (CP violation)
const cp_asymmetry = isMatter ? 1.0 : 0.95;

return cp_asymmetry * (sdkp + sdn + qcc + eos + vfe);
```

};

const calculateKapnackEntropy = (t, asymmetry) => {
// Kapnack entropy integral: ∫[S(t) + ΔH(t) + ∇·φ_SDN(t)] dt
const S_t = -asymmetry * Math.log(Math.abs(asymmetry) + 1e-12);
const deltaH_t = Math.abs(calculateVFE(t)) * 0.1;
const div_phi_sdn = Math.abs(calculateSDN(t)) * 0.01;
return S_t + deltaH_t + div_phi_sdn;
};

const stepSimulation = () => {
const t = currentTime;
const dt = params.dt;

```
const psi_m = psiMRef.current;
const psi_am = psiAmRef.current;

const mag_m_sq = complexMagnitude(psi_m) ** 2;
const mag_am_sq = complexMagnitude(psi_am) ** 2;

// Forcing terms
const F_m = calculateForcing(t, true);
const F_am = calculateForcing(t, false);

// Coupled ODE system
const growth_m = (params.lambda_m + F_m) - params.gamma_m * mag_m_sq - params.mu * mag_am_sq;
const growth_am = (params.lambda_am + F_am) - params.gamma_am * mag_am_sq - params.mu * mag_m_sq;

// Euler step
psiMRef.current = {
  real: psi_m.real + dt * growth_m * psi_m.real,
  imag: psi_m.imag + dt * growth_m * psi_m.imag
};

psiAmRef.current = {
  real: psi_am.real + dt * growth_am * psi_am.real,
  imag: psi_am.imag + dt * growth_am * psi_am.imag
};

// Calculate asymmetry and entropy
const total_density = mag_m_sq + mag_am_sq;
const asymmetry = total_density > 0 ? (mag_m_sq - mag_am_sq) / total_density : 0;
const entropy_cost = calculateKapnackEntropy(t, asymmetry);

// Track entropy integral
setEntropyIntegral(prev => prev + entropy_cost * dt);

// Detect matter dominance onset
if (!matterDominanceOnset && asymmetry > 0.1) {
  setMatterDominanceOnset(t);
}

// Update data
const newPoint = {
  time: t,
  matter: complexMagnitude(psiMRef.current),
  antimatter: complexMagnitude(psiAmRef.current),
  asymmetry: asymmetry,
  entropy: entropy_cost,
  sdkp: calculateSDKP(t),
  sdn: calculateSDN(t),
  qcc: calculateQCC(t),
  eos: calculateEOS(t),
  vfe: calculateVFE(t),
  total_forcing_m: calculateForcing(t, true),
  total_forcing_am: calculateForcing(t, false)
};

setData(prev => [...prev.slice(-999), newPoint]);
setCurrentTime(t + dt);

// Check for completion
if (t >= params.max_time) {
  setIsRunning(false);
  setFinalMetrics({
    finalAsymmetry: asymmetry,
    matterAmplitude: complexMagnitude(psiMRef.current),
    antimatterAmplitude: complexMagnitude(psiAmRef.current),
    entropyIntegral: entropyIntegral,
    matterDominanceOnset: matterDominanceOnset || 'Not detected',
    targetRatio: Math.abs(asymmetry / params.target_asymmetry),
    convergenceStatus: Math.abs(asymmetry - params.target_asymmetry) < 1e-8 ? 'Converged' : 'In progress'
  });
}
```

};

useEffect(() => {
if (isRunning) {
intervalRef.current = setInterval(stepSimulation, 50);
} else {
clearInterval(intervalRef.current);
}
return () => clearInterval(intervalRef.current);
}, [isRunning, currentTime, params]);

const resetSimulation = () => {
setIsRunning(false);
setCurrentTime(0);
setData([]);
setFinalMetrics(null);
setEntropyIntegral(0);
setMatterDominanceOnset(null);
psiMRef.current = { real: 1e-4, imag: 0 };
psiAmRef.current = { real: 1e-4, imag: 0 };
};

const updateParam = (key, value) => {
setParams(prev => ({ …prev, [key]: parseFloat(value) }));
};

return (
<div className="w-full max-w-7xl mx-auto p-6 bg-gray-900 text-white">
<div className="mb-6">
<h1 className="text-3xl font-bold mb-2 bg-gradient-to-r from-blue-400 to-purple-600 bg-clip-text text-transparent">
SDKP-SD&N-QCC-EOS-VFE Framework
</h1>
<p className="text-gray-300">Matter-Antimatter Asymmetry Simulation</p>
</div>

```
  {/* Control Panel */}
  <div className="mb-6 bg-gray-800 rounded-lg p-4">
    <div className="flex items-center gap-4 mb-4">
      <button
        onClick={() => setIsRunning(!isRunning)}
        className="flex items-center gap-2 px-4 py-2 bg-blue-600 hover:bg-blue-700 rounded-lg transition-colors"
      >
        {isRunning ? <Pause className="w-4 h-4" /> : <Play className="w-4 h-4" />}
        {isRunning ? 'Pause' : 'Start'}
      </button>
      
      <button
        onClick={resetSimulation}
        className="flex items-center gap-2 px-4 py-2 bg-red-600 hover:bg-red-700 rounded-lg transition-colors"
      >
        <RotateCcw className="w-4 h-4" />
        Reset
      </button>
      
      <button
        onClick={() => setShowSettings(!showSettings)}
        className="flex items-center gap-2 px-4 py-2 bg-gray-600 hover:bg-gray-700 rounded-lg transition-colors"
      >
        <Settings className="w-4 h-4" />
        Parameters
      </button>
      
      <div className="text-sm text-gray-300">
        Time: {currentTime.toFixed(1)} / {params.max_time}
      </div>
    </div>

    {/* Current Status */}
    {data.length > 0 && (
      <div className="grid grid-cols-2 md:grid-cols-5 gap-4 text-sm">
        <div className="bg-blue-900/50 p-3 rounded">
          <div className="text-blue-400">Matter |ψₘ|</div>
          <div className="text-lg font-mono">{data[data.length - 1]?.matter.toFixed(6)}</div>
        </div>
        <div className="bg-red-900/50 p-3 rounded">
          <div className="text-red-400">Antimatter |ψₐₘ|</div>
          <div className="text-lg font-mono">{data[data.length - 1]?.antimatter.toFixed(6)}</div>
        </div>
        <div className="bg-green-900/50 p-3 rounded">
          <div className="text-green-400">Asymmetry η</div>
          <div className="text-lg font-mono">{data[data.length - 1]?.asymmetry.toExponential(3)}</div>
          <div className="text-xs text-gray-400">Target: {params.target_asymmetry.toExponential(1)}</div>
        </div>
        <div className="bg-purple-900/50 p-3 rounded">
          <div className="text-purple-400">Entropy Cost</div>
          <div className="text-lg font-mono">{entropyIntegral.toExponential(3)}</div>
        </div>
        <div className="bg-orange-900/50 p-3 rounded">
          <div className="text-orange-400">VFE Pulse</div>
          <div className="text-lg font-mono">{data[data.length - 1]?.vfe.toFixed(6)}</div>
        </div>
      </div>
    )}
  </div>

  {/* Parameter Controls */}
  {showSettings && (
    <div className="mb-6 bg-gray-800 rounded-lg p-4">
      <h3 className="text-lg font-semibold mb-4">Framework Parameters</h3>
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
        <div>
          <label className="block text-sm text-gray-300 mb-1">α₁ (SDKP): {params.alpha1.toFixed(3)}</label>
          <input
            type="range"
            min="0"
            max="0.5"
            step="0.01"
            value={params.alpha1}
            onChange={(e) => updateParam('alpha1', e.target.value)}
            className="w-full"
          />
        </div>
        <div>
          <label className="block text-sm text-gray-300 mb-1">α₂ (SD&N): {params.alpha2.toFixed(3)}</label>
          <input
            type="range"
            min="0"
            max="0.3"
            step="0.01"
            value={params.alpha2}
            onChange={(e) => updateParam('alpha2', e.target.value)}
            className="w-full"
          />
        </div>
        <div>
          <label className="block text-sm text-gray-300 mb-1">α₃ (QCC): {params.alpha3.toFixed(3)}</label>
          <input
            type="range"
            min="0"
            max="0.3"
            step="0.01"
            value={params.alpha3}
            onChange={(e) => updateParam('alpha3', e.target.value)}
            className="w-full"
          />
        </div>
        <div>
          <label className="block text-sm text-gray-300 mb-1">α₄ (EOS): {params.alpha4.toFixed(3)}</label>
          <input
            type="range"
            min="0"
            max="0.2"
            step="0.01"
            value={params.alpha4}
            onChange={(e) => updateParam('alpha4', e.target.value)}
            className="w-full"
          />
        </div>
        <div>
          <label className="block text-sm text-gray-300 mb-1">α₅ (VFE): {params.alpha5.toFixed(3)}</label>
          <input
            type="range"
            min="0"
            max="0.5"
            step="0.01"
            value={params.alpha5}
            onChange={(e) => updateParam('alpha5', e.target.value)}
            className="w-full"
          />
        </div>
        <div>
          <label className="block text-sm text-gray-300 mb-1">VFE Center: {params.vfe_center}</label>
          <input
            type="range"
            min="100"
            max="900"
            step="10"
            value={params.vfe_center}
            onChange={(e) => updateParam('vfe_center', e.target.value)}
            className="w-full"
          />
        </div>
        <div className="flex items-center gap-2">
          <input
            type="checkbox"
            checked={params.eos_enabled}
            onChange={(e) => setParams(prev => ({ ...prev, eos_enabled: e.target.checked }))}
            className="w-4 h-4"
          />
          <label className="text-sm text-gray-300">Enable EOS Time Dilation</label>
        </div>
      </div>
    </div>
  )}

  {/* Charts */}
  <div className="grid grid-cols-1 lg:grid-cols-2 gap-6 mb-6">
    <div className="bg-gray-800 rounded-lg p-4">
      <h3 className="text-lg font-semibold mb-4">Matter vs Antimatter Amplitudes</h3>
      <ResponsiveContainer width="100%" height={300}>
        <LineChart data={data}>
          <CartesianGrid strokeDasharray="3 3" stroke="#374151" />
          <XAxis dataKey="time" stroke="#9CA3AF" />
          <YAxis stroke="#9CA3AF" />
          <Tooltip 
            contentStyle={{ backgroundColor: '#1F2937', border: '1px solid #374151' }}
            labelStyle={{ color: '#E5E7EB' }}
          />
          <Legend />
          <Line type="monotone" dataKey="matter" stroke="#3B82F6" name="Matter ψₘ" strokeWidth={2} dot={false} />
          <Line type="monotone" dataKey="antimatter" stroke="#EF4444" name="Antimatter ψₐₘ" strokeWidth={2} dot={false} />
        </LineChart>
      </ResponsiveContainer>
    </div>

    <div className="bg-gray-800 rounded-lg p-4">
      <h3 className="text-lg font-semibold mb-4">Asymmetry Evolution</h3>
      <ResponsiveContainer width="100%" height={300}>
        <LineChart data={data}>
          <CartesianGrid strokeDasharray="3 3" stroke="#374151" />
          <XAxis dataKey="time" stroke="#9CA3AF" />
          <YAxis stroke="#9CA3AF" />
          <Tooltip 
            contentStyle={{ backgroundColor: '#1F2937', border: '1px solid #374151' }}
            labelStyle={{ color: '#E5E7EB' }}
          />
          <Legend />
          <Line type="monotone" dataKey="asymmetry" stroke="#10B981" name="Asymmetry η" strokeWidth={2} dot={false} />
        </LineChart>
      </ResponsiveContainer>
    </div>
  </div>

  {/* Framework Components */}
  <div className="bg-gray-800 rounded-lg p-4 mb-6">
    <h3 className="text-lg font-semibold mb-4">Framework Component Forcings</h3>
    <ResponsiveContainer width="100%" height={300}>
      <LineChart data={data}>
        <CartesianGrid strokeDasharray="3 3" stroke="#374151" />
        <XAxis dataKey="time" stroke="#9CA3AF" />
        <YAxis stroke="#9CA3AF" />
        <Tooltip 
          contentStyle={{ backgroundColor: '#1F2937', border: '1px solid #374151' }}
          labelStyle={{ color: '#E5E7EB' }}
        />
        <Legend />
        <Line type="monotone" dataKey="sdkp" stroke="#F59E0B" name="SDKP" strokeWidth={1} dot={false} />
        <Line type="monotone" dataKey="sdn" stroke="#8B5CF6" name="SD&N" strokeWidth={1} dot={false} />
        <Line type="monotone" dataKey="qcc" stroke="#EC4899" name="QCC" strokeWidth={1} dot={false} />
        <Line type="monotone" dataKey="eos" stroke="#06B6D4" name="EOS" strokeWidth={1} dot={false} />
        <Line type="monotone" dataKey="vfe" stroke="#F97316" name="VFE" strokeWidth={2} dot={false} />
      </LineChart>
    </ResponsiveContainer>
  </div>

  {/* Final Results */}
  {finalMetrics && (
    <div className="bg-gray-800 rounded-lg p-4">
      <h3 className="text-lg font-semibold mb-4">Final Results</h3>
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
        <div className="bg-green-900/50 p-4 rounded">
          <div className="text-green-400 text-sm">Final Asymmetry</div>
          <div className="text-xl font-mono">{finalMetrics.finalAsymmetry.toFixed(8)}</div>
          <div className="text-xs text-gray-400">Target: ~6×10⁻¹⁰</div>
        </div>
        <div className="bg-blue-900/50 p-4 rounded">
          <div className="text-blue-400 text-sm">Matter Amplitude</div>
          <div className="text-xl font-mono">{finalMetrics.matterAmplitude.toFixed(6)}</div>
        </div>
        <div className="bg-red-900/50 p-4 rounded">
          <div className="text-red-400 text-sm">Antimatter Amplitude</div>
          <div className="text-xl font-mono">{finalMetrics.antimatterAmplitude.toFixed(6)}</div>
        </div>
        <div className="bg-purple-900/50 p-4 rounded">
          <div className="text-purple-400 text-sm">Entropy Cost</div>
          <div className="text-xl font-mono">{finalMetrics.entropyEstimate.toFixed(2)}e-7</div>
        </div>
      </div>
    </div>
  )}
</div>
```

);
};

export default MatterAntimatterSimulator;
