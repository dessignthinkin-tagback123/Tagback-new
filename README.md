
import { useState } from "react"; import { Card, CardContent } from "@/components/ui/card"; import { Button } from "@/components/ui/button"; import { Input } from "@/components/ui/input"; import QRCode from "react-qr-code";

export default function TagBackLostFound() { const [scanResult, setScanResult] = useState(""); const [status, setStatus] = useState("idle"); const [ownerInfo, setOwnerInfo] = useState(null); const [newOwnerName, setNewOwnerName] = useState(""); const [newOwnerContact, setNewOwnerContact] = useState(""); const [generatedQR, setGeneratedQR] = useState(null);

const handleScan = () => { // Mock QR scan process setStatus("scanned"); setScanResult("QR123456"); setOwnerInfo({ name: "John Doe", contact: "johndoe@email.com" }); };

const notifyOwner = () => { setStatus("notified"); };

const markDelivered = () => { setStatus("delivered"); };

const generateQR = () => { const details = { name: newOwnerName, contact: newOwnerContact }; setGeneratedQR(JSON.stringify(details)); setOwnerInfo(details); setStatus("qrGenerated"); };

return (

TagBack Lost & Found
      {status === "idle" && (
        <div className="text-center space-y-4">
          <p className="text-gray-600">Scan the QR tag or generate a new one.</p>
          <div className="flex justify-center gap-4">
            <Button onClick={handleScan}>Scan QR</Button>
          </div>

          <div className="mt-6 space-y-3">
            <Input
              placeholder="Enter Owner Name"
              value={newOwnerName}
              onChange={(e) => setNewOwnerName(e.target.value)}
            />
            <Input
              placeholder="Enter Contact Info"
              value={newOwnerContact}
              onChange={(e) => setNewOwnerContact(e.target.value)}
            />
            <Button onClick={generateQR}>Generate QR</Button>
          </div>
        </div>
      )}

      {status === "scanned" && ownerInfo && (
        <div className="space-y-4">
          <p className="text-gray-600">QR Code Scanned: {scanResult}</p>
          <p className="text-gray-800 font-semibold">Owner: {ownerInfo.name}</p>
          <p className="text-gray-600">Contact: {ownerInfo.contact}</p>
          <Button onClick={notifyOwner}>Notify Owner</Button>
        </div>
      )}

      {status === "notified" && (
        <div className="space-y-4 text-center">
          <p className="text-green-600 font-semibold">Owner has been notified!</p>
          <Button onClick={markDelivered}>Mark as Delivered</Button>
        </div>
      )}

      {status === "delivered" && (
        <div className="text-center">
          <p className="text-blue-600 font-semibold">Item marked as delivered/claimed ✅</p>
        </div>
      )}

      {status === "qrGenerated" && generatedQR && (
        <div className="space-y-4 text-center">
          <p className="text-gray-600">QR Code generated for {ownerInfo.name}</p>
          <div className="flex justify-center">
            <QRCode value={generatedQR} size={180} />
          </div>
        </div>
      )}
    </CardContent>
  </Card>
</div>
); }

