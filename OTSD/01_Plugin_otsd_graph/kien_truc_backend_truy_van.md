# Kiến trúc backend: truy vấn trực tiếp Wazuh Indexer

```
Trình duyệt (frontend React)
   │  POST /api/otsd_graph/query  { from, to, otsa, ... }
   ▼
Backend plugin (server/routes → server/services)
   ├── Wazuh Indexer : client.msearch / client.search  → index wazuh-alerts-*
   └── Wazuh Server API : GET /agents  (qua plugin wazuh-core)
   │  tổng hợp: nút, cạnh, cảnh báo, chuỗi tấn công
   ▼
JSON đồ thị trả về frontend → Cytoscape vẽ
```

## 1. Frontend chỉ gọi API backend (`public/services/graph-api.ts`)

```ts
export async function queryGraph(http: HttpStart, request: GraphQueryRequest) {
  return http.post<GraphQueryResponse>(API_GRAPH_QUERY_PATH, {   // /api/otsd_graph/query
    body: JSON.stringify(request),
  });
}
```

## 2. Route backend gọi thẳng Wazuh Indexer (`server/routes/graph.ts`)

```ts
router.post({ path: API_GRAPH_QUERY_PATH, validate: { body: graphQueryBodySchema } },
  async (context, request, response) => {
    const plan = buildGraphTierPlan(request.body, config);       // dựng truy vấn theo bộ lọc
    const [msearchRes, agents] = await Promise.all([
      context.core.opensearch.client.asCurrentUser.msearch({     // gọi Wazuh Indexer
        body: plan.msearchBody,
      }),
      getAgentsCached(context, config),                          // gọi Wazuh Server API
    ]);
    const graph = assembleTieredGraphResponse(request.body, plan.entries,
      msearchRes.body.responses, config, Date.now() - startMs, agents);
    return response.ok({ body: graph });                         // chỉ trả kết quả đã tổng hợp
  });
```

## 3. Lấy cảnh báo cho chuỗi tấn công, phân trang trên Indexer (`server/services/attack_chain_service.ts`)

```ts
while (docs.length < maxDocs) {
  const res = await client.search({
    index,                                                      // wazuh-alerts-*
    body: {
      ...body, size,
      sort: [{ timestamp: { order: 'asc' } }, { id: { order: 'asc' } }],
      ...(after ? { search_after: after } : {}),                // phân trang, tối đa 50.000 log
    },
  });
  const hits = res.body?.hits?.hits || [];
  for (const h of hits) docs.push(h._source);
  after = hits[hits.length - 1]?.sort;
}
```

## 4. Gọi Wazuh Server API lấy danh sách agent (`server/services/wazuh_client.ts`)

```ts
const res = await wazuhCore.api.client.asInternalUser.request(
  'GET', '/agents', { params: { limit: 500 } }, { apiHostID: hosts[0].id },
);
const agents = res.data.data.affected_items.map((a) => normalizeWazuhAgent(a, config));
```

Các API backend khác theo cùng cách: `/chains` (chuỗi tấn công), `/killchain` (máy trạng thái KCSM/NKCSM), `/mitre/graph` (đồ thị technique), `/node_detail`, `/inventory/inferred`, `/caldera/evaluate`.
