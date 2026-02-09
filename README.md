import React, { useState } from 'react';

const PortalCICREI = () => {
  const [prospecto, setProspecto] = useState({ nombre: '', email: '', duda: '' });
  const [status, setStatus] = useState('');

  // H-01: Registro de Prospectos
  const handleRegistro = (e) => {
    e.preventDefault();
    if (prospecto.nombre && prospecto.email) {
      setStatus('Registro exitoso. Pronto te contactaremos.'); // Simulación de validación JS 
    }
  };

  return (
    <div style={{ padding: '20px', fontFamily: 'Arial', maxWidth: '600px', margin: 'auto' }}>
      <header>
        <h1>SIGEEA - Portal CICREI</h1>
        <p><i>"La educación debe adaptarse a la vida de las personas"</i> [cite: 13]</p>
      </header>

      {/* H-01: Formulario de Registro */}
      <section style={{ border: '1px solid #ccc', padding: '15px', borderRadius: '8px' }}>
        <h2>Registro de Información (Admisiones)</h2>
        <form onSubmit={handleRegistro}>
          <input 
            type="text" placeholder="Nombre completo" 
            onChange={(e) => setProspecto({...prospecto, nombre: e.target.value})}
            style={{ display: 'block', width: '100%', marginBottom: '10px' }}
          />
          <input 
            type="email" placeholder="Correo electrónico" 
            onChange={(e) => setProspecto({...prospecto, email: e.target.value})}
            style={{ display: 'block', width: '100%', marginBottom: '10px' }}
          />
          <button type="submit">Enviar mis datos</button>
        </form>
        {status && <p style={{ color: 'green' }}>{status}</p>}
      </section>

      {/* H-02: Sistema de Tickets / Gestión de Dudas */}
      <section style={{ marginTop: '20px', border: '1px solid #ccc', padding: '15px', borderRadius: '8px' }}>
        <h2>Sistema de Tickets (Dudas)</h2>
        <textarea 
          placeholder="¿En qué podemos ayudarte?" 
          style={{ width: '100%', height: '80px' }}
          onChange={(e) => setProspecto({...prospecto, duda: e.target.value})}
        ></textarea>
        <button style={{ marginTop: '10px', backgroundColor: '#007bff', color: 'white' }}>
          Abrir Ticket de Soporte
        </button>
      </section>
    </div>
  );
};

export default PortalCICREI;# sigeea
