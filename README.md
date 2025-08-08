# Limited-Partnership
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Limited Partnership Dashboard - Full Version</title>
    <style>
        * { box-sizing: border-box; }
        
        body {
            margin: 0;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif;
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            min-height: 100vh;
        }
        
        .header {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            color: white;
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid rgba(255, 255, 255, 0.2);
        }
        
        .header h1 {
            margin: 0;
            font-size: 24px;
            font-weight: 300;
            letter-spacing: 1px;
        }
        
        .toolbar {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }
        
        .toolbar button {
            background: rgba(255, 255, 255, 0.2);
            color: white;
            border: 1px solid rgba(255, 255, 255, 0.3);
            padding: 8px 16px;
            border-radius: 20px;
            cursor: pointer;
            font-size: 14px;
            transition: all 0.3s ease;
        }
        
        .toolbar button:hover {
            background: rgba(255, 255, 255, 0.3);
            transform: translateY(-1px);
        }
        
        .toolbar button.active {
            background: #2196F3;
            border-color: #2196F3;
        }
        
        .toolbar .separator {
            width: 1px;
            background: rgba(255, 255, 255, 0.3);
            margin: 0 5px;
        }
        
        .main {
            display: flex;
            height: calc(100vh - 70px);
            padding: 10px;
            gap: 10px;
        }
        
        .canvas {
            flex: 1;
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            position: relative;
            overflow: hidden;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
        }
        
        .sidebar {
            width: 350px;
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            padding: 20px;
            overflow-y: auto;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
        }
        
        .sidebar.hidden {
            display: none;
        }
        
        .component {
            position: absolute;
            background: white;
            border: 2px solid #333;
            padding: 12px 24px;
            border-radius: 10px;
            cursor: move;
            user-select: none;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
            font-weight: 500;
            transition: all 0.3s ease;
            z-index: 10;
        }
        
        .component:hover {
            border-color: #2196F3;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.15);
        }
        
        .component.selected {
            background: #2196F3;
            color: white;
            border-color: #1976D2;
        }
        
        .component .delete-btn {
            position: absolute;
            top: -8px;
            right: -8px;
            background: #f44336;
            color: white;
            border: none;
            border-radius: 50%;
            width: 24px;
            height: 24px;
            cursor: pointer;
            display: none;
            font-size: 16px;
            line-height: 1;
        }
        
        .component:hover .delete-btn {
            display: block;
        }
        
        .section {
            margin-bottom: 25px;
        }
        
        .section h3 {
            margin: 0 0 15px 0;
            color: #333;
            font-size: 18px;
        }
        
        input, select, textarea {
            width: 100%;
            padding: 10px;
            margin: 5px 0;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 14px;
            font-family: inherit;
        }
        
        textarea {
            min-height: 80px;
            resize: vertical;
        }
        
        label {
            display: block;
            margin-top: 10px;
            margin-bottom: 5px;
            color: #666;
            font-size: 13px;
            font-weight: 500;
        }
        
        .btn-primary {
            background: #2196F3;
            color: white;
            border: none;
            padding: 12px;
            width: 100%;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            font-weight: 500;
        }
        
        .btn-primary:hover {
            background: #1976D2;
        }
        
        .btn-success {
            background: #4CAF50;
            color: white;
            border: none;
            padding: 12px;
            width: 100%;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            font-weight: 500;
            margin-top: 10px;
        }
        
        .btn-success:hover {
            background: #45a049;
        }
        
        .metrics {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
        }
        
        .metric {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 15px;
            border-radius: 10px;
            text-align: center;
        }
        
        .metric-value {
            font-size: 28px;
            font-weight: bold;
            margin-bottom: 5px;
        }
        
        .metric-label {
            font-size: 12px;
            opacity: 0.9;
        }
        
        .revenue-result {
            margin-top: 15px;
            padding: 15px;
            background: #e3f2fd;
            border-radius: 8px;
            text-align: center;
        }
        
        .revenue-result strong {
            display: block;
            font-size: 20px;
            color: #1976D2;
            margin-bottom: 5px;
        }
        
        .revenue-result small {
            color: #666;
            font-size: 12px;
        }
        
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.5);
            align-items: center;
            justify-content: center;
            z-index: 1000;
        }
        
        .modal-content {
            background: white;
            padding: 30px;
            border-radius: 15px;
            width: 450px;
            max-width: 90%;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
        }
        
        .modal h3 {
            margin: 0 0 20px 0;
            font-size: 24px;
            color: #333;
        }
        
        .modal-buttons {
            display: flex;
            gap: 10px;
            margin-top: 20px;
        }
        
        .modal-buttons button {
            flex: 1;
            padding: 12px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            font-weight: 500;
        }
        
        .modal-buttons .cancel {
            background: #f5f5f5;
            color: #666;
        }
        
        .modal-buttons .confirm {
            background: #2196F3;
            color: white;
        }
        
        svg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 5;
        }
        
        .connection {
            stroke-width: 2;
            fill: none;
            pointer-events: stroke;
            cursor: pointer;
        }
        
        .connection.management {
            stroke: #2196F3;
        }
        
        .connection.investment {
            stroke: #4CAF50;
        }
        
        .connection.partnership {
            stroke: #9C27B0;
            stroke-dasharray: 5,5;
        }
        
        .connection.ownership {
            stroke: #FF9800;
            stroke-width: 3;
        }
        
        .connection.advisory {
            stroke: #607D8B;
            stroke-dasharray: 2,2;
        }
        
        .connection:hover {
            stroke-width: 4;
            opacity: 0.8;
        }
        
        .connection-label {
            font-size: 11px;
            fill: #666;
            text-anchor: middle;
            pointer-events: none;
        }
        
        .legend {
            position: absolute;
            bottom: 20px;
            left: 20px;
            background: rgba(255, 255, 255, 0.9);
            padding: 15px;
            border-radius: 10px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
            font-size: 12px;
        }
        
        .legend-item {
            display: flex;
            align-items: center;
            margin-bottom: 8px;
        }
        
        .legend-line {
            width: 30px;
            height: 2px;
            margin-right: 10px;
            position: relative;
        }
        
        .info-message {
            padding: 15px;
            background: #f5f5f5;
            border-radius: 8px;
            color: #666;
            text-align: center;
        }
        
        .risk-section {
            margin-top: 20px;
        }
        
        .risk-matrix {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
        }
        
        .risk-item {
            padding: 15px;
            border-radius: 8px;
            text-align: center;
            color: white;
            cursor: pointer;
            font-size: 14px;
            font-weight: 500;
            transition: transform 0.2s;
        }
        
        .risk-item:hover {
            transform: scale(1.05);
        }
        
        .risk-low {
            background: #4CAF50;
        }
        
        .risk-medium {
            background: #FF9800;
        }
        
        .risk-high {
            background: #f44336;
        }
        
        .checklist-item {
            display: flex;
            align-items: center;
            padding: 10px;
            margin: 5px 0;
            background: white;
            border: 1px solid #e0e0e0;
            border-radius: 5px;
            cursor: pointer;
        }
        
        .checklist-item input {
            width: auto;
            margin: 0 10px 0 0;
        }
        
        .checklist-item.completed {
            background: #e8f5e9;
            border-color: #4CAF50;
        }
        
        .checklist-item label {
            margin: 0;
            cursor: pointer;
            color: #333;
        }
        
        .save-indicator {
            position: fixed;
            top: 80px;
            right: 20px;
            background: #4CAF50;
            color: white;
            padding: 12px 24px;
            border-radius: 5px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
            display: none;
            z-index: 1000;
        }
    </style>
</head>
<body>
    <div class="header">
        <h1>Limited Partnership Architecture Dashboard</h1>
        <div class="toolbar">
            <button onclick="togglePanel()">👁️ Toggle Panel</button>
            <button onclick="showAddComponentModal()">➕ Add Component</button>
            <button onclick="showAddConnectionModal()">🔗 Add Connection</button>
            <button onclick="toggleEditMode()" id="edit-btn">✏️ Edit Mode</button>
            <button onclick="toggleDeleteMode()" id="delete-btn">🗑️ Delete Mode</button>
            <div class="separator"></div>
            <button onclick="saveData()">💾 Save</button>
            <button onclick="exportData()">📥 Export</button>
            <button onclick="importData()">📤 Import</button>
            <button onclick="resetDashboard()">🔄 Reset</button>
        </div>
    </div>
    
    <div class="main">
        <div class="canvas" id="canvas">
            <svg>
                <defs>
                    <marker id="arrowhead" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
                        <polygon points="0 0, 10 3, 0 6" fill="#666" />
                    </marker>
                    <marker id="arrowhead-management" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
                        <polygon points="0 0, 10 3, 0 6" fill="#2196F3" />
                    </marker>
                    <marker id="arrowhead-investment" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
                        <polygon points="0 0, 10 3, 0 6" fill="#4CAF50" />
                    </marker>
                    <marker id="arrowhead-partnership" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
                        <polygon points="0 0, 10 3, 0 6" fill="#9C27B0" />
                    </marker>
                    <marker id="arrowhead-ownership" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
                        <polygon points="0 0, 10 3, 0 6" fill="#FF9800" />
                    </marker>
                    <marker id="arrowhead-advisory" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
                        <polygon points="0 0, 10 3, 0 6" fill="#607D8B" />
                    </marker>
                </defs>
                <g id="connections"></g>
            </svg>
            
            <div class="legend">
                <div class="legend-item">
                    <div class="legend-line" style="background: #2196F3;"></div>
                    <span>Management</span>
                </div>
                <div class="legend-item">
                    <div class="legend-line" style="background: #4CAF50;"></div>
                    <span>Investment</span>
                </div>
                <div class="legend-item">
                    <div class="legend-line" style="background: #9C27B0; background-image: repeating-linear-gradient(90deg, #9C27B0 0, #9C27B0 5px, transparent 5px, transparent 10px);"></div>
                    <span>Partnership</span>
                </div>
                <div class="legend-item">
                    <div class="legend-line" style="background: #FF9800; height: 3px;"></div>
                    <span>Ownership</span>
                </div>
                <div class="legend-item">
                    <div class="legend-line" style="background: #607D8B; background-image: repeating-linear-gradient(90deg, #607D8B 0, #607D8B 2px, transparent 2px, transparent 4px);"></div>
                    <span>Advisory</span>
                </div>
            </div>
            
            <div class="component" id="gp" style="left: 50px; top: 100px;">
                General Partner
                <button class="delete-btn" onclick="deleteComponent('gp')">×</button>
            </div>
            <div class="component" id="lp" style="left: 250px; top: 100px;">
                Limited Partner
                <button class="delete-btn" onclick="deleteComponent('lp')">×</button>
            </div>
            <div class="component" id="entity" style="left: 150px; top: 200px;">
                Partnership Entity
                <button class="delete-btn" onclick="deleteComponent('entity')">×</button>
            </div>
        </div>
        
        <div class="sidebar" id="sidebar">
            <div class="section">
                <h3>Component Details</h3>
                <div id="details">
                    <div class="info-message">Select a component to view and edit details</div>
                </div>
            </div>
            
            <div class="section">
                <h3>Dashboard Metrics</h3>
                <div class="metrics">
                    <div class="metric">
                        <div class="metric-value" id="comp-count">3</div>
                        <div class="metric-label">Components</div>
                    </div>
                    <div class="metric">
                        <div class="metric-value" id="conn-count">0</div>
                        <div class="metric-label">Connections</div>
                    </div>
                </div>
            </div>
            
            <div class="section">
                <h3>Revenue Calculator</h3>
                <label>Assets Under Management ($)</label>
                <input type="number" id="aum" value="1000000" onchange="calcRevenue()">
                <label>Management Fee (%)</label>
                <input type="number" id="mgmt-fee" value="2" step="0.1" onchange="calcRevenue()">
                <label>Performance Fee (%) - Carried Interest</label>
                <input type="number" id="perf-fee" value="20" onchange="calcRevenue()">
                <div class="revenue-result">
                    <strong>Annual Management Fee: $<span id="revenue">20,000</span></strong>
                    <small>Based on AUM × Management Fee%<br>(Performance fees require return data)</small>
                </div>
            </div>
            
            <div class="section">
                <h3>Risk Assessment</h3>
                <div class="risk-matrix">
                    <div class="risk-item risk-low" onclick="showRisk('liability')">
                        Limited Liability
                    </div>
                    <div class="risk-item risk-medium" onclick="showRisk('compliance')">
                        Compliance
                    </div>
                    <div class="risk-item risk-high" onclick="showRisk('gp-exposure')">
                        GP Exposure
                    </div>
                </div>
            </div>
            
            <div class="section">
                <h3>Compliance Checklist</h3>
                <div id="checklist">
                    <div class="checklist-item" onclick="toggleCheck(this)">
                        <input type="checkbox" id="check1">
                        <label for="check1">LP Registration with Companies Office</label>
                    </div>
                    <div class="checklist-item" onclick="toggleCheck(this)">
                        <input type="checkbox" id="check2">
                        <label for="check2">Partnership Agreement Executed</label>
                    </div>
                    <div class="checklist-item" onclick="toggleCheck(this)">
                        <input type="checkbox" id="check3">
                        <label for="check3">Annual Return Filed</label>
                    </div>
                    <div class="checklist-item" onclick="toggleCheck(this)">
                        <input type="checkbox" id="check4">
                        <label for="check4">Tax Registration Complete</label>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <div class="modal" id="component-modal">
        <div class="modal-content">
            <h3>Add New Component</h3>
            <label>Component Name</label>
            <input type="text" id="new-name" placeholder="Enter component name">
            <label>Component Type</label>
            <select id="new-type">
                <option value="Management">Management</option>
                <option value="Investment">Investment</option>
                <option value="Operations">Operations</option>
                <option value="Energy">Energy</option>
                <option value="Partnership">Partnership</option>
            </select>
            <label>Description</label>
            <textarea id="new-desc" placeholder="Enter description"></textarea>
            <div class="modal-buttons">
                <button class="cancel" onclick="closeModal('component-modal')">Cancel</button>
                <button class="confirm" onclick="createComponent()">Add Component</button>
            </div>
        </div>
    </div>
    
    <div class="modal" id="connection-modal">
        <div class="modal-content">
            <h3>Add Connection</h3>
            <label>From Component</label>
            <select id="conn-from"></select>
            <label>To Component</label>
            <select id="conn-to"></select>
            <label>Connection Type</label>
            <select id="conn-type">
                <option value="management">Management (Controls/Manages)</option>
                <option value="investment">Investment (Capital Flow)</option>
                <option value="partnership">Partnership (Agreement)</option>
                <option value="ownership">Ownership (Owns/Controls)</option>
                <option value="advisory">Advisory (Advises/Consults)</option>
            </select>
            <div class="modal-buttons">
                <button class="cancel" onclick="closeModal('connection-modal')">Cancel</button>
                <button class="confirm" onclick="createConnection()">Add Connection</button>
            </div>
        </div>
    </div>
    
    <div class="save-indicator" id="save-indicator">✓ Saved</div>
    
    <script>
        // Data storage
        let components = {
            'gp': { 
                name: 'General Partner', 
                type: 'Management', 
                description: 'Manages the fund with unlimited liability but typically structured as LLC',
                liabilityType: 'Unlimited (Joint and Several)',
                responsibilities: 'Day-to-day operations, investment decisions, LP reporting'
            },
            'lp': { 
                name: 'Limited Partner', 
                type: 'Investment', 
                description: 'Provides capital with limited liability. Must remain passive to maintain protection.',
                liabilityType: 'Limited to capital contributed',
                responsibilities: 'Capital contribution, passive investment'
            },
            'entity': { 
                name: 'Partnership Entity', 
                type: 'Partnership', 
                description: 'The LP structure registered under Limited Partnerships Act',
                liabilityType: 'Pass-through entity',
                responsibilities: 'Central LP entity, holds assets, distributes returns'
            }
        };
        
        let connections = [];
        let selected = null;
        let dragging = null;
        let offset = { x: 0, y: 0 };
        let editMode = false;
        let deleteMode = false;
        
        // Initialize
        document.addEventListener('DOMContentLoaded', function() {
            loadData();
            setupComponents();
            drawConnections();
            updateMetrics();
            calcRevenue();
            
            // Set up auto-save
            setInterval(autoSave, 30000); // Auto-save every 30 seconds
        });
        
        function setupComponents() {
            document.querySelectorAll('.component').forEach(el => {
                el.addEventListener('mousedown', startDrag);
                el.addEventListener('click', selectComponent);
            });
        }
        
        function togglePanel() {
            const sidebar = document.getElementById('sidebar');
            const canvas = document.getElementById('canvas');
            
            if (sidebar.classList.contains('hidden')) {
                sidebar.classList.remove('hidden');
            } else {
                sidebar.classList.add('hidden');
            }
            
            setTimeout(drawConnections, 100);
        }
        
        function toggleEditMode() {
            editMode = !editMode;
            document.getElementById('edit-btn').classList.toggle('active');
            if (selected) showDetails();
        }
        
        function toggleDeleteMode() {
            deleteMode = !deleteMode;
            document.getElementById('delete-btn').classList.toggle('active');
            
            document.querySelectorAll('.delete-btn').forEach(btn => {
                btn.style.display = deleteMode ? 'block' : 'none';
            });
        }
        
        function startDrag(e) {
            if (e.target.classList.contains('delete-btn')) return;
            
            dragging = e.currentTarget;
            const rect = dragging.getBoundingClientRect();
            const parent = dragging.parentElement.getBoundingClientRect();
            offset.x = e.clientX - rect.left;
            offset.y = e.clientY - rect.top;
            
            document.addEventListener('mousemove', drag);
            document.addEventListener('mouseup', stopDrag);
            e.preventDefault();
        }
        
        function drag(e) {
            if (!dragging) return;
            const parent = dragging.parentElement.getBoundingClientRect();
            const x = e.clientX - parent.left - offset.x;
            const y = e.clientY - parent.top - offset.y;
            
            dragging.style.left = Math.max(0, Math.min(parent.width - dragging.offsetWidth, x)) + 'px';
            dragging.style.top = Math.max(0, Math.min(parent.height - dragging.offsetHeight, y)) + 'px';
            
            drawConnections();
        }
        
        function stopDrag() {
            dragging = null;
            document.removeEventListener('mousemove', drag);
            document.removeEventListener('mouseup', stopDrag);
        }
        
        function selectComponent(e) {
            if (e.target.classList.contains('delete-btn')) return;
            
            document.querySelectorAll('.component').forEach(c => c.classList.remove('selected'));
            e.currentTarget.classList.add('selected');
            selected = e.currentTarget.id;
            showDetails();
        }
        
        function showDetails() {
            const comp = components[selected];
            if (!comp) return;
            
            let html = '';
            if (editMode) {
                html = `
                    <label>Name</label>
                    <input id="edit-name" value="${comp.name}" onchange="updateComponent('name', this.value)">
                    <label>Type</label>
                    <select id="edit-type" onchange="updateComponent('type', this.value)">
                        <option value="Management" ${comp.type === 'Management' ? 'selected' : ''}>Management</option>
                        <option value="Investment" ${comp.type === 'Investment' ? 'selected' : ''}>Investment</option>
                        <option value="Operations" ${comp.type === 'Operations' ? 'selected' : ''}>Operations</option>
                        <option value="Energy" ${comp.type === 'Energy' ? 'selected' : ''}>Energy</option>
                        <option value="Partnership" ${comp.type === 'Partnership' ? 'selected' : ''}>Partnership</option>
                    </select>
                    <label>Liability Type</label>
                    <input id="edit-liability" value="${comp.liabilityType || ''}" onchange="updateComponent('liabilityType', this.value)">
                    <label>Responsibilities</label>
                    <textarea id="edit-resp" onchange="updateComponent('responsibilities', this.value)">${comp.responsibilities || ''}</textarea>
                    <label>Description</label>
                    <textarea id="edit-desc" onchange="updateComponent('description', this.value)">${comp.description || ''}</textarea>
                    <button class="btn-success" onclick="saveChanges()">Save Changes</button>
                `;
            } else {
                html = `
                    <div style="margin-bottom: 15px;">
                        <strong>Name:</strong> ${comp.name}
                    </div>
                    <div style="margin-bottom: 15px;">
                        <strong>Type:</strong> ${comp.type}
                    </div>
                    <div style="margin-bottom: 15px;">
                        <strong>Liability Type:</strong> ${comp.liabilityType || 'Not specified'}
                    </div>
                    <div style="margin-bottom: 15px;">
                        <strong>Responsibilities:</strong><br>
                        ${comp.responsibilities || 'Not specified'}
                    </div>
                    <div style="margin-bottom: 15px;">
                        <strong>Description:</strong><br>
                        ${comp.description || 'No description'}
                    </div>
                `;
            }
            
            document.getElementById('details').innerHTML = html;
        }
        
        function updateComponent(field, value) {
            if (selected && components[selected]) {
                components[selected][field] = value;
            }
        }
        
        function saveChanges() {
            if (selected) {
                const el = document.getElementById(selected);
                el.childNodes[0].textContent = components[selected].name;
                showSaveIndicator();
            }
        }
        
        function deleteComponent(id) {
            if (confirm('Delete this component and all its connections?')) {
                delete components[id];
                document.getElementById(id).remove();
                
                connections = connections.filter(c => c.from !== id && c.to !== id);
                drawConnections();
                updateMetrics();
                
                if (selected === id) {
                    selected = null;
                    document.getElementById('details').innerHTML = '<div class="info-message">Select a component to view details</div>';
                }
            }
        }
        
        function drawConnections() {
            const svg = document.getElementById('connections');
            svg.innerHTML = '';
            
            connections.forEach((conn, index) => {
                const fromEl = document.getElementById(conn.from);
                const toEl = document.getElementById(conn.to);
                
                if (!fromEl || !toEl) return;
                
                const fromRect = fromEl.getBoundingClientRect();
                const toRect = toEl.getBoundingClientRect();
                const canvasRect = document.getElementById('canvas').getBoundingClientRect();
                
                const fromX = fromRect.left + fromRect.width / 2 - canvasRect.left;
                const fromY = fromRect.top + fromRect.height / 2 - canvasRect.top;
                const toX = toRect.left + toRect.width / 2 - canvasRect.left;
                const toY = toRect.top + toRect.height / 2 - canvasRect.top;
                
                const angle = Math.atan2(toY - fromY, toX - fromX);
                const startX = fromX + Math.cos(angle) * (fromRect.width / 2);
                const startY = fromY + Math.sin(angle) * (fromRect.height / 2);
                const endX = toX - Math.cos(angle) * (toRect.width / 2 + 15);
                const endY = toY - Math.sin(angle) * (toRect.height / 2 + 15);
                
                // Create path
                const path = document.createElementNS('http://www.w3.org/2000/svg', 'path');
                const midX = (startX + endX) / 2;
                const midY = (startY + endY) / 2;
                const d = `M ${startX} ${startY} Q ${midX} ${midY - 20} ${endX} ${endY}`;
                
                path.setAttribute('d', d);
                path.setAttribute('class', `connection ${conn.type}`);
                path.setAttribute('marker-end', `url(#arrowhead-${conn.type})`);
                
                path.onclick = function() {
                    if (deleteMode) {
                        if (confirm('Delete this connection?')) {
                            connections.splice(index, 1);
                            drawConnections();
                            updateMetrics();
                        }
                    }
                };
                
                svg.appendChild(path);
                
                // Add label
                const text = document.createElementNS('http://www.w3.org/2000/svg', 'text');
                text.setAttribute('x', midX);
                text.setAttribute('y', midY - 25);
                text.setAttribute('class', 'connection-label');
                text.textContent = conn.type.charAt(0).toUpperCase() + conn.type.slice(1);
                svg.appendChild(text);
            });
        }
        
        function updateMetrics() {
            document.getElementById('comp-count').textContent = Object.keys(components).length;
            document.getElementById('conn-count').textContent = connections.length;
        }
        
        function calcRevenue() {
            const aum = parseFloat(document.getElementById('aum').value) || 0;
            const fee = parseFloat(document.getElementById('mgmt-fee').value) || 0;
            const revenue = aum * (fee / 100);
            document.getElementById('revenue').textContent = revenue.toLocaleString();
        }
        
        function showRisk(type) {
            const risks = {
                'liability': 'Limited partners must avoid management activities to maintain limited liability protection. Safe harbor provisions in the partnership agreement should clearly define permitted activities.',
                'compliance': 'Annual returns must be filed with Companies Office. Partnership agreement must be kept current. Additional requirements apply if structured as managed investment scheme.',
                'gp-exposure': 'General Partners have unlimited joint and several liability. Mitigation: Use limited liability company as GP, maintain adequate insurance, and establish capital buffers.'
            };
            alert(risks[type]);
        }
        
        function toggleCheck(item) {
            const checkbox = item.querySelector('input');
            checkbox.checked = !checkbox.checked;
            if (checkbox.checked) {
                item.classList.add('completed');
            } else {
                item.classList.remove('completed');
            }
        }
        
        function showAddComponentModal() {
            document.getElementById('component-modal').style.display = 'flex';
        }
        
        function showAddConnectionModal() {
            const fromSelect = document.getElementById('conn-from');
            const toSelect = document.getElementById('conn-to');
            
            fromSelect.innerHTML = '<option value="">Select component...</option>';
            toSelect.innerHTML = '<option value="">Select component...</option>';
            
            Object.entries(components).forEach(([id, comp]) => {
                fromSelect.innerHTML += `<option value="${id}">${comp.name}</option>`;
                toSelect.innerHTML += `<option value="${id}">${comp.name}</option>`;
            });
            
            document.getElementById('connection-modal').style.display = 'flex';
        }
        
        function closeModal(id) {
            document.getElementById(id).style.display = 'none';
            // Clear inputs
            if (id === 'component-modal') {
                document.getElementById('new-name').value = '';
                document.getElementById('new-desc').value = '';
            }
        }
        
        function createComponent() {
            const name = document.getElementById('new-name').value;
            if (!name) {
                alert('Please enter a component name');
                return;
            }
            
            const id = 'comp-' + Date.now();
            const type = document.getElementById('new-type').value;
            const desc = document.getElementById('new-desc').value;
            
            components[id] = {
                name: name,
                type: type,
                description: desc,
                liabilityType: '',
                responsibilities: ''
            };
            
            const div = document.createElement('div');
            div.className = 'component';
            div.id = id;
            div.style.left = '50px';
            div.style.top = '50px';
            div.innerHTML = `${name}<button class="delete-btn" onclick="deleteComponent('${id}')">×</button>`;
            
            div.addEventListener('mousedown', startDrag);
            div.addEventListener('click', selectComponent);
            
            document.getElementById('canvas').appendChild(div);
            updateMetrics();
            closeModal('component-modal');
        }
        
        function createConnection() {
            const from = document.getElementById('conn-from').value;
            const to = document.getElementById('conn-to').value;
            const type = document.getElementById('conn-type').value;
            
            if (!from || !to) {
                alert('Please select both components');
                return;
            }
            
            if (from === to) {
                alert('Cannot connect component to itself');
                return;
            }
            
            connections.push({ from, to, type });
            drawConnections();
            updateMetrics();
            closeModal('connection-modal');
        }
        
        function showSaveIndicator() {
            const indicator = document.getElementById('save-indicator');
            indicator.style.display = 'block';
            setTimeout(() => {
                indicator.style.display = 'none';
            }, 2000);
        }
        
        function saveData() {
            const data = {
                components: components,
                connections: connections,
                positions: {},
                calculator: {
                    aum: document.getElementById('aum').value,
                    mgmtFee: document.getElementById('mgmt-fee').value,
                    perfFee: document.getElementById('perf-fee').value
                },
                checklist: {},
                sidebarHidden: document.getElementById('sidebar').classList.contains('hidden'),
                timestamp: new Date().toISOString()
            };
            
            // Save positions
            document.querySelectorAll('.component').forEach(el => {
                data.positions[el.id] = {
                    left: el.style.left,
                    top: el.style.top
                };
            });
            
            // Save checklist state
            document.querySelectorAll('.checklist-item input').forEach((cb, i) => {
                data.checklist['check' + (i + 1)] = cb.checked;
            });
            
            localStorage.setItem('lp-dashboard-full', JSON.stringify(data));
            showSaveIndicator();
        }
        
        function loadData() {
            const saved = localStorage.getItem('lp-dashboard-full');
            if (!saved) {
                // Set default connections
                connections = [
                    { from: 'gp', to: 'entity', type: 'management' },
                    { from: 'lp', to: 'entity', type: 'investment' }
                ];
                return;
            }
            
            try {
                const data = JSON.parse(saved);
                
                // Load components
                if (data.components) {
                    components = data.components;
                    
                    // Clear and recreate components
                    document.querySelectorAll('.component').forEach(el => el.remove());
                    
                    Object.entries(components).forEach(([id, comp]) => {
                        const div = document.createElement('div');
                        div.className = 'component';
                        div.id = id;
                        div.style.left = data.positions[id]?.left || '50px';
                        div.style.top = data.positions[id]?.top || '50px';
                        div.innerHTML = `${comp.name}<button class="delete-btn" onclick="deleteComponent('${id}')">×</button>`;
                        document.getElementById('canvas').appendChild(div);
                    });
                    
                    setupComponents();
                }
                
                // Load connections
                if (data.connections) {
                    connections = data.connections;
                }
                
                // Load calculator
                if (data.calculator) {
                    document.getElementById('aum').value = data.calculator.aum;
                    document.getElementById('mgmt-fee').value = data.calculator.mgmtFee;
                    document.getElementById('perf-fee').value = data.calculator.perfFee;
                }
                
                // Load checklist
                if (data.checklist) {
                    Object.entries(data.checklist).forEach(([id, checked]) => {
                        const cb = document.getElementById(id);
                        if (cb) {
                            cb.checked = checked;
                            if (checked) {
                                cb.parentElement.classList.add('completed');
                            }
                        }
                    });
                }
                
                // Load sidebar state
                if (data.sidebarHidden) {
                    document.getElementById('sidebar').classList.add('hidden');
                }
                
            } catch (err) {
                console.error('Error loading data:', err);
            }
        }
        
        function autoSave() {
            saveData();
        }
        
        function exportData() {
            const data = {
                components: components,
                connections: connections,
                positions: {},
                exported: new Date().toISOString()
            };
            
            document.querySelectorAll('.component').forEach(el => {
                data.positions[el.id] = {
                    left: el.style.left,
                    top: el.style.top
                };
            });
            
            const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'lp-dashboard-' + new Date().toISOString().split('T')[0] + '.json';
            a.click();
        }
        
        function importData() {
            const input = document.createElement('input');
            input.type = 'file';
            input.accept = '.json';
            input.onchange = function(e) {
                const file = e.target.files[0];
                const reader = new FileReader();
                reader.onload = function(e) {
                    try {
                        const data = JSON.parse(e.target.result);
                        
                        // Clear existing
                        document.querySelectorAll('.component').forEach(el => el.remove());
                        components = {};
                        connections = [];
                        
                        // Import components
                        if (data.components) {
                            components = data.components;
                            Object.entries(components).forEach(([id, comp]) => {
                                const div = document.createElement('div');
                                div.className = 'component';
                                div.id = id;
                                div.style.left = data.positions?.[id]?.left || '50px';
                                div.style.top = data.positions?.[id]?.top || '50px';
                                div.innerHTML = `${comp.name}<button class="delete-btn" onclick="deleteComponent('${id}')">×</button>`;
                                document.getElementById('canvas').appendChild(div);
                            });
                            setupComponents();
                        }
                        
                        // Import connections
                        if (data.connections) {
                            connections = data.connections;
                        }
                        
                        drawConnections();
                        updateMetrics();
                        saveData();
                        
                        alert('Import successful!');
                    } catch (err) {
                        alert('Error importing file: ' + err.message);
                    }
                };
                reader.readAsText(file);
            };
            input.click();
        }
        
        function resetDashboard() {
            if (confirm('Reset dashboard to default? This will clear all your changes.')) {
                localStorage.removeItem('lp-dashboard-full');
                location.reload();
            }
        }
        
        // Close modals on outside click
        document.querySelectorAll('.modal').forEach(modal => {
            modal.onclick = function(e) {
                if (e.target === this) {
                    this.style.display = 'none';
                }
            };
        });
    </script>
</body>
</html>
