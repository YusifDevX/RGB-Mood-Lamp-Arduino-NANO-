int r=9, g=10, b=11;

void setup() {
  pinMode(r,OUTPUT);
  pinMode(g,OUTPUT);
  pinMode(b,OUTPUT);
}

void loop() {
  for(int i=0;i<255;i++){
    analogWrite(r,i);
    analogWrite(g,255-i);
    analogWrite(b,(i/2));
    delay(10);
  }
}
