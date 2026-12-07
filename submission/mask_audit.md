# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở dòng này chỉ 37/1194 token (3,1%) mang loss: lời gọi `assign_vehicle` cuối cùng và token kết thúc `<|im_end|>`.
Phần yêu cầu, các quyết định trước và kết quả `get_shipment`/`find_vehicles` vẫn được đưa vào context để model chọn xe, nhưng không bị chấm loss ở quyết định này.
Tool result là dữ kiện do môi trường trả về; nếu dạy model dự đoán nó, model có thể tự bịa kết quả công cụ thay vì chờ phản hồi thật.
Mode `everything` đưa cả 1194 token vào loss, bao gồm tool result, nên không phù hợp với mục tiêu chỉ học quyết định của assistant.
Chỉ lượt cuối trong bản render cả trajectory có prefix khớp inference (1/4); tách một dòng cho mỗi quyết định giúp prefix của quyết định được train khớp lúc chạy.
