<template>
  <div >
    <div id="cy"/>
  </div>

</template>

<script setup>
import yaml from "js-yaml";
import { onMounted } from "vue";
async function loadYaml() {
  const res = await fetch("/finger-rel.yaml");
  const text = await res.text();
  return yaml.load(text); // 解析成 JS 对象
}
function autoWrap(text, maxLen) {
  return text.replace(new RegExp(`(.{${maxLen}})`, 'g'), '$1\n');
}
const lv1 = ['Finger','Clearing','Maker','Broker','User','Agent'];
const lv2 = ['AdminApi融合','AppApi融合','WebApi融合','Socket网关','TradeApi融合','SystemApi融合'];
const lv1x = 100
const lv2x = 500
const lv3x = 900
const space = 100
const ySpace = 110
async function getEls(){
  const data = await loadYaml();
  const elements = [];
  const rel = []
  let x = 0,y=0,y1 = 0,y2=0,y3=0,nodes=[],nodeId=''
  for (const group in data){
    elements.push({data: {id: group, label: autoWrap(group, 10)}})
    if(lv1.includes(group)){
      x = lv1x
      y1=y1+space
    }else if(lv2.includes(group)){
      x = lv2x
      y2=y2+space
    }else{
      x = lv3x
      y3=y3+space
    }

    nodes = data[group] ?? {}
    for(const node in nodes){
      if(!node || node === '0') continue
      if(lv1.includes(group)){
        y1=y1+ySpace
        y = y1
      }else if(lv2.includes(group)){
        y2=y2+ySpace
        y = y2
      }else{
        y3=y3+ySpace
        y = y3
      }
      nodeId=group+'.'+node
      elements.push({data: {id: nodeId,parent:group, label: autoWrap(node, 8)},position:{x,y}})
      for(const relStr of (nodes[node]??[])){
        if(!relStr.includes('.')){
          continue
        }
        rel.push({data: {id: 'rel_'+rel.length,label:'', "source": nodeId, "target": relStr,'actions':''}})
      }
    }
  }
  return elements.concat(rel)
}

onMounted(async () => {
  const elements = await getEls();

  const cy = cytoscape({
    container: document.getElementById("cy"),
    elements,
    autoungrabify: true,
    // layout: { name: "breadthfirst", directed: true, padding: 10 },
    layout: { name: 'preset' }, // 自动布局
    style: [
      {
        selector: 'node',
        style: {
          'background-color': '#6495ED',
          'label': 'data(label)',
          'color': '#fff',
          'shape': 'roundrectangle',
          'text-valign': 'center',
          'text-halign': 'center',
          'width': 100,
          'height': 100,
          'font-size': 12,
          'text-wrap': 'wrap',
        }
      },
      {
        selector: 'edge',
        style: {
          'width': 2,
          'line-color': '#aaa',
          'target-arrow-color': '#aaa',
          'target-arrow-shape': 'triangle',
          'curve-style': 'bezier',
          'label': 'data(actions)',
          'font-size': 10,
          'text-rotation': 'autorotate',
          'text-margin-x': 0,
          'text-margin-y': -10
        }
      },
      {
        selector: '.highlighted',
        style: {
          'background-color': '#FFBA37',
          'line-color': '#FFBA37',
          'target-arrow-color': '#FFBA37',
          'color':'#000',
          'transition-property': 'background-color, line-color, target-arrow-color',
          'transition-duration': '0.5s'
        }
      },
      {
        selector: '$node > node',   // 父节点样式（group）
        style: {
          'background-opacity': 0.1,
          'border-color': '#999',
          'border-width': 2,
          'shape': 'roundrectangle',
          'color':'#000',
          'text-valign': 'top',
          'text-halign': 'center',
          'text-margin-y': -10,  // 向上偏移，使标签在外部
          'font-weight': 'bold',
          'font-size': 14
        }
      }
    ],

  });
  cy.on('tap', 'node', function(evt){
    cy.elements().removeClass('highlighted'); // 清除之前高亮
    var node = evt.target;
    node.addClass('highlighted');
    node.connectedEdges().addClass('highlighted');
    node.connectedEdges().connectedNodes().addClass('highlighted');
  });
});
</script>

<style>
#cy {
  width: 90vw;
  height: 90vh;
  border: 1px solid #ccc;
  display: block;
  margin: 0 auto;
}
</style>
