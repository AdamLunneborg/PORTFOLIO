<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Unreal Loop Architecture</title>
  <style>
    body {
      margin: 0;
      background: #0f1117;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
    }
    .mermaid {
      padding: 24px;
    }
  </style>
</head>
<body>
  <pre class="mermaid">
flowchart TD
    Data["ULoopStateData<br/>Authored state definition<br/>Entry and regular pieces · next state"]
    State["AStateManagerV2<br/>Runtime progression<br/>Conditions · visits · completed pieces"]
    Path["APathManagerV2<br/>Spatial management<br/>Select · place · restore · retire"]
    BP["Local Blueprints<br/>Designer-authored interactions<br/>Puzzles · doors · presentation"]
    Piece["APathPiece<br/>Modular environment<br/>Geometry · local state · Blueprint hooks"]
    Connector["APathConnector<br/>Connection anchors<br/>Direction · reciprocal connection"]
    Data -->|Defines state| State
    State ---|Active state context| Path
    Path -->|Manages active and reusable pieces| Piece
    BP -->|Reports local gameplay events| Piece
    Piece -->|Reports visits and conditions| State
    Piece -->|Owns| Connector
    classDef authored fill:#182c32,stroke:#57c7b5,color:#e7f8f3;
    classDef runtime fill:#232d44,stroke:#83aaff,color:#f0f4ff;
    classDef spatial fill:#302b24,stroke:#e6b66e,color:#fff6e8;
    class Data,BP authored;
    class State,Path runtime;
    class Piece,Connector spatial;
  </pre>

  <script type="module">
    import mermaid from 'https://jsdelivr.net';
    mermaid.initialize({ startOnLoad: true, theme: 'dark' });
  </script>
</body>
</html>
