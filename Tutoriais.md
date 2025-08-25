## 🏗️ **Organização de Tipos TypeScript**

### **Tipos para Componentes**

Sempre defina as interfaces dos componentes no arquivo `src/types/components.ts`, exemplo:

```typescript
// path: src/types/components.ts

export interface MeuComponenteProps {
  titulo: string;
  descricao?: string;
  onPress?: () => void;
}
```

### **Tipos para Telas**

Para tipos específicos de telas, use o arquivo `src/types/screens.ts`, exemplo:

```typescript
// path: src/types/screens.ts

export interface Usuario {
  id: string;
  nome: string;
  email: string;
  telefone?: string;
}

export interface Produto {
  id: string;
  nome: string;
  preco: number;
  descricao: string;
}
```

### **Benefícios da Centralização**
- ✅ Reutilização de tipos entre componentes
- ✅ Melhor organização e manutenibilidade
- ✅ Tree-shaking otimizado com `import type`
- ✅ Facilita refatorações e mudanças de tipos

## 🧩 Criando Componentes Personalizados

```typescript
// path: src/components/MeuComponente.tsx

// <--- imports --->
import React from 'react';
import { View } from '@/src/components/ui/view';
import { Text } from '@/src/components/ui/text';
import { useColors } from '@/src/hooks/useColors';

// importa o type das props do componente
import type { MeuComponenteProps } from '@/src/types/components';

// <--- função de retorno do componente --->
export function MeuComponente({ titulo, descricao, onPress }: MeuComponenteProps) {
  // <--- lógica e demais propriedades para funcionamento do componente --->
  const colors = useColors();

  // <--- construção do componente --->
  return (
    <View className="p-4 rounded-lg border border-outline-200">
      <Text className="font-ifood-bold text-lg text-typography-900">
        {titulo}
      </Text>
      {descricao && (
        <Text className="font-ifood-regular text-typography-600 mt-2">
          {descricao}
        </Text>
      )}
    </View>
  );
}
```

## 📱 Criando Telas

```typescript
// path: app/nova_tela.tsx

// <--- imports --->
import React from 'react';
import { ScrollView } from 'react-native';
import { View } from '@/src/components/ui/view';
import { Text } from '@/src/components/ui/text';
import { Strings } from '@/src/constants/Strings';
import { useColors } from '@/src/hooks/useColors';

// <--- função de retorno da tela --->
export default function NovaTelaScreen() {
  // <--- lógica e demais propriedades para funcionamento da tela --->
  const colors = useColors();

  // <--- construção da tela --->
  return (
    <ScrollView className="flex-1 bg-background-0">
      <View className="p-4">
        <Text className="font-ifood-bold text-2xl text-typography-900 mb-4">
          Minha Nova Tela
        </Text>
        
        <Text className="font-ifood-regular text-typography-600">
          Conteúdo da tela aqui
        </Text>
      </View>
    </ScrollView>
  );
}
```

## 📝 Boas Práticas

### 4. **Styling**
- Use classes do Tailwind/NativeWind sempre que possível
- Evite estilos inline (`style` prop)
- Use o hook `useColors()` para cores dinâmicas baseadas no tema
- Prefira classes utilitárias: `className="p-4 rounded-lg"`

### 5. **Performance**
- Use `React.memo` para componentes que re-renderizam frequentemente
- Implemente `useMemo` e `useCallback` quando necessário
- Otimize listas com `FlatList` ao invés de `ScrollView` + `map`

### 6. **Constantes**
- Adicione textos em `src/constants/Strings.ts`
- Use cores definidas em `src/constants/Colors.ts`
- Centralize configurações em arquivos de constantes

### 7. **Acessibilidade**
- Sempre adicione `accessibilityLabel` em elementos interativos
- Use `accessibilityHint` quando necessário